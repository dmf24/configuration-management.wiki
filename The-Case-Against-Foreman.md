## The Case Against Foreman

*"Nor would a wise man, seeing that he was in a hole, go to work and blindly dig it deeper..."*

We, WARP DevOps, are heavily invested in using The Foreman provisioning application.  It has been in service now for over 3 years, and in my opinion works well enough that it's not worth taking the effort to throw out and replace entirely.  However, I strongly believe that increasing the scope and role of this tool, such as for management of cloud provisioning, is a **grave mistake**.  A frustrating week blocked on resolving tedious issues with Foreman has motivated me to document and explain the fundamental deficiencies and problems with this tool and why we should be limiting its role not expanding it.  We should use Terraform (or something similar) for cloud infrastructure and eventually even on-site Virtual Machine provisioning.  I predict it will be a far better experience than trying to force an unsuitable tool like Foreman into this role.

I've been an administrator of PXE boot environments for 13 years, and while every one had its issues (multiple/stale DHCP processes was always fun), Foreman is easily the worst value in terms of cost (time and toil) vs benefits(automation, coordination).  And I make that assessment before counting whatever time Bhanu spends doing most of the maintenance on it.

I'd have preferred not to spend the time to write a 4,000 word argument.  I have been pointing out Foreman's problems for a long time.  But it seems it is necessary to make a more comprehensive case.  Expanding the role of Foreman is a very bad idea that we, certainly I, will definitely regret.  It might seem like a slightly easier path today, but the hassles and headaches of long-term commitment are not worth it.

### Strong Coupling and Weak Cohesion.

A key problem with Foreman, and the main architectural reason why this week has been a disaster for me, is that it introduces unnecessary coupling between components of the infrastructure, creating a complex single point of failure that brings down the entire workflow.  Although the application itself has a modular design, from an infrastructure standpoint it is effectively one monolithic service.

Although sometimes unavoidable, [strong coupling](https://en.wikipedia.org/wiki/Coupling_(computer_programming)) and [weak cohesion](https://en.wikipedia.org/wiki/Cohesion_(computer_science)) are traits generally associated with poorly designed systems.  Coupled components of Foreman include (but are not limited to):

- DNS checker
- DNS/DHCP updater
- VMWare provisioner
- Boot templates (kickstart files, etc.)
- Puppet reporting
- Host database

For something like the DHCP integration, we did not even save any work on writing our own scripts.  The way Foreman talks to the Infoblox is through a custom script, which is then tightly coupled into the Foreman system.  This is only apparent if you have a very good understanding of the Foreman system and how it's all put together.  I'm willing to bet that our new team members had no idea that the infoblox smart proxy is based on a [custom script written in-house](https://github.com/sjoeboo/iblox), nor would they ever learn by using Foreman, that is until it breaks and they had to dig into the unfamiliar internals to figure out what happened, leading to unexpected delays.

In a loosely coupled system, this abstraction is not hidden behind a monolithic application for no good reason.  You don't need a new concept of a "smart-proxy" you just have different programs doing one thing well and working together (McIlroy *[A Quarter Century of Unix](https://homepage.cs.uri.edu/~thenry/resources/unix_art/ch01s06.html)*).  In this way, you gain transparency, flexibility, and reliability.  If one component is broken, you can just troubleshoot that component directly and not worry about anything else.

Perhaps the most important benefit of loose coupling is the reliability.  Components that should not be critical are made critical in a tightly-coupled system.  In this case, a conflict introduced by installing a new component into the system caused the entire system to fail, and was followed up by a problem with communication problem with an internal component.  As I write this, we're stuck on needing to upgrade a simple OS package (ca-certificates), in order to troubleshoot the DHCP smart-proxy's inability to communicate with the infoblox.  Upgrading these packages is of course something we should do, but because the system is tightly coupled, we have to update the repositories for the whole server and upgrade everything at once.  In a loosely coupled system, you could just temporarily run your infoblox script from a node with a valid, updated CA store.

Although it is easy to point out all of these problems as standard System Administration, it's critical to understand that this server isn't directly solving any problems for users.  This server is there to help us build the servers that people actually use to get work done.  Time we spend troubleshooting problems on core infrastructure is time we are NOT spending improving user-facing systems.  Ideally, time spent investing on infrastructure improvement will yield permanent improvement in efficiency over the long haul.  Untangling a dependency hell on the provisioning system feels like treading water at best, regression at worst.  I'll cover this more in the section on Accidental Complexity.

As a final note, it is possible to have scenarios where having a bunch of tightly coupled components can yield beneficial.  Model-View-Controller (MVC) web frameworks like Rails and Django are good examples of tightly-coupled systems that became popular by offering a single package that solves a whole pile of standard problems that many web developers face.  But it's worth noting that as technology has evolved, popularity of those monolithic frameworks has declined somewhat in favor of microservice architecture with single-function components working together.  Incidentally, tight coupling is one of Puppet's problems as well, but that's outside the scope of this argument.

Regardless, it is my argument that Foreman's components are too tightly coupled.  We gain little by having the infoblox connectivity wrapped in a foreman smart proxy abstraction.  We gain little by having the "Create Host" workflow part of the same web GUI as the Puppet reporting features.  And we lose a lot when one of those fails and brings down the whole workflow.

### Foreman Fails Infrastructure as Code

Infrastructure as Code is a buzzword, but it has a [very clear meaning](https://www.hashicorp.com/resources/what-is-infrastructure-as-code) as buzzwords go.  It means your computing infrastructure is defined in source code, and the infrastructure itself can be generated automatically through execution of the code.  This has many advantages, especially in cloud/IaaS deployments where the infrastructure itself can (and should) be dynamic.  IaC can be self-documented and versioned (eg in github), code can be reused to maintain consistency and avoid repetitious toil, and it can be automated to speed nearly every step of the process-- from gaining the ability to define abstractions suitable for your own environment, to hooking to continuous integration to allow very quick scaling up and down of resources as demands change.

IaC done well can also faciliate centralization without burdensome overly-coupled components.  The IaC repository becomes the single source of truth for what *should* be, and then other automated tools can report on the intended state versus the actual state (note that adding too many 3rd party libraries to an IaC repository obscures conscious intent making it less valuable as a source of truth).   In fact, in the ideal scenario, infrastructure code is fully consumable by multiple agents, leading to perfect balance between centralized truth and decentralized, loosely-coupled agents.  This ideal is probably not achievable by us, but we can avoid going in the opposite direction.  Good IaC means that at the very least you will be able to leverage standard file and text-processing tools such as find, grep, sed, awk, and your favorite text-editor to automate incidental tasks as you encounter them, something not possible to do with a restrictive GUI like Foreman.  It's moderately distressing that I even have to point this out to on a team with Unix competentency as a required core skill.

There are two major types of IaC relevant to us: declarative and imperative.  Declarative is where the infrastructure code defines a static infrastructure and the tool converges resources to match the declaration, while imperative basically means sequential instructions for building and destroying resources.  Terraform is a declarative system, whereas the 200-line script I wrote for Amir's PredictProtein mini-cluster would be imperative.  Note that tool was reasonably idempotent and interactive, but most of the relevant logic constraining how the cluster would look was baked into the script itself.  Imperative tends to work best for highly dynamic systems, while declarative works well for less dynamic systems (note that all cloud and virtual deployments tend to be more dynamic than physical hardware on premises).

#### Foreman is a Web Application, not IaC

I hope it is obvious that Foreman does not do any of this very well. Although Foreman does automate a number of individual steps in the provisioning process and has some features specifically geared toward that, Foreman does not have anything like a versioned code repository that defines the infrastructure.  The Foreman experience is oriented around a web-based GUI where you click through web forms with text fields and drop-down boxes.  The experience of creating a new virtual machine is a single-threaded, manual process that is prone to failure and requires making numerous decisions that don't always have obvious answers.  The fact that foreman can reach out to the infoblox to suggest a new IP is cool and all, but that saves me like 5 seconds of checking the IPs myself, and costs me god knows how much time having to log in to the VPN and the log into the website and fill out all these forms one at time each I want to create a virtual machine.  This is almost the textbook definition of toil([SRE Book](https://landing.google.com/sre/sre-book/chapters/eliminating-toil/)).

One of the first experiences I had with foreman was a situation where I'd already created a DNS entry and wanted to finish up the PXE configuration and such in foreman, but the whole process failed out silently.  After several attempts and wondering why nothing was happening I had to go dig into server logs to find where it was getting confused. I think we might have addressed this issue but regardless, what I actually did was just make sure I never stepped on Foreman's toes ever again.  This problem hits on everything I've brought up so far.  The sequential, manual process hidden by a web GUI, and tightly coupled components with limited ability to handle scenarios outside the specific conditions the tool expects to find, such as the very simple scenario where a resource already exists.

I mentioned drop-down boxes above.  This is another serious issue.  In proper IaC, definitions and values can be commented, explained, or even restricted with test in a flexible and transparent manner.  Tracing any given value and definition through code is a straightforward matter that may not require you do to anything but grep through the repository you already have cloned in your working directory and then reading the relevant code files.  This is not the case when you encounter cryptic multiple-questions with mysterious answers.

Consider the first thing you see when you "Create Host."  You must select a *Host Group*.  What is a *Host Group*?  This is not explained.  You can see a list of options.  The options look like this:

- Default
- Default/Admin
- Default/Compute-7
- Default/DataBase
- Default/iops
- Default/Login-7
- Default/rits-lab-servers
- Default/Splunk
- Default/Transfer
- L4-servers
- L4-servers/HCP

Although the names might give some small clue as to what answer you should provide, there's still zero explanation for what it actually means to place a host in a given group.  You can learn some by clicking through the GUI to find the place where you define host groups, but there won't be any comments or history or anything that tells you anything about WHY the configuration is the way it is or what you should answer, or if you should create a new host group or use an existing one.

The "Deploy On" has 3 options:

- Bare Metal
- VMWare
- VMWare2

What's VMWare2?  Have never seen that before.  There's no comment nearby.  There's no commit message telling me who added this and when.

There are 14 options for compute profile.  The names are somewhat descriptive, like "infra-3-Large" but still it is not clear at all what this is actually changing.  There are 12 partition table defitions, and you can't see what those partition table rules actually are without clicking out of your dialog and digging through some other area of the web GUI.

At no point in the "create machine" process, do you actually get to look at the kickstart file that will be used to provision the machine, either in template or full-rendered form, and certainly not in version control with a full commit history of changes.  This simple degree of transparency, which has been easy in every single previous net-boot architecture that I have used in the past decade, is painfully annoying to do in Foreman.  At the moment, I'm clicking through the GUI and I can't even remember where the kickstart templates are even stored.  In real IaC, I could just do something like `find . | grep kickstart` or `git log --oneline | grep -i kickstart` and have the answer in seconds.  Here's actually doing this in the system we had before Foreman:

```
[13:30:04]dmf24@app-apache2-prod01.rc.hms.harvard.edu:~/ooo-rc-pcm
$ find . | grep kickstart
./ansible/roles/cobbler/templates/var/lib/cobbler/kickstarts
./ansible/roles/cobbler/templates/var/lib/cobbler/kickstarts/rc.seed
./ansible/roles/cobbler/templates/kickstart_files
./ansible/roles/cobbler/templates/kickstart_files/rckvm.ks
./ansible/roles/cobbler/templates/kickstart_files/rckvm.seed
./ansible/roles/cobbler/templates/kickstart_files/rcvm.ks
./ansible/roles/cobbler/templates/kickstart_files/rc.ks
./ansible/roles/cobbler/templates/kickstart_files/rc.seed
./ansible/roles/cobbler/templates/kickstart_files/omero.ks
./ansible/roles/cobbler/templates/kickstart_files/omero.seed
```
```
[13:29:07]dmf24@app-apache2-prod01.rc.hms.harvard.edu:~/ooo-rc-pcm
$ git log --oneline | grep -i kickstart
e0fab7e Merge pull request #1703 from hmsrc/bp85_vm_kickstart
9631a76 update kickstart file for VMs
816055e Tweaking omero kickstart file
b03cd6c Merge pull request #1242 from hmsrc/tfhartmann/add-puppet-to-kickstart
50a051b more kickstart cleanup inline with running config
d4f0ead Add omero.ks to the kickstart_files list
4162460 Merge pull request #316 from hmsrc/tfhartmann/issue#300-kickstart-file
348deda updated keys for clarinet002-150 after testing new kickstart file in #316
cd22937 Add kickstart file specification to admin02
f03caea kickstart for IBM blade servers with mlx cards
ce28c57 Consolidate kickstart files and move their location in the templates forlder to kickstart_files/ rather than the destination path
705e701 Merge pull request #50 from hmsrc/kickstart
5cc961f Merge pull request #11 from hmsrc/bug/centos6.6_kickstart_updates
91bb8d4 centos 6.6 kickstart
a4d79e5 Update authorized keys for rckvm.ks kickstart file, which had not been updated previously
904a14a changed size=0 to size=1 for local volgroup, http://ramblings.narrabilis.com/kickstart-size0
c57c0b7 Added kickstart file for KVM guests, and adjusted partition scheme vars for cobbler kickstart files #471208
b44045d Changed default partition sizes for rc.ks kickstart file
2eac6ee Added --ondisk=sda to the kickstart part commands
f6f443d Update systems management SSH key in Cobbler kickstart file.
a0de305 Consolidate kickstart files.
9be0238 Check for and obtain ssh public key from ~/.ssh/<ssh_key_pair>.pub for kickstart files.
```

And if course you can easily look at any specific commit to see what specific changes were made and often why.  If there is a way to do this with foreman, it involves some special Foreman method that I don't know about and would have to learn, instead of just being able to use standard general purpose vcs and unix tools from the command line where I spend most of my time anyway.

#### But what about hammer-cli or the foreman API?

It might be possible to design an effective IaC system using the foreman API or command-line interface.  But the fact is: we have not built one.  If we were to design and implement IaC, we'd want to consider whether building it with foreman would be better or worse than some other tool (such as Terraform).  And either way, using the CLI or API does not address any of the other issues with Foreman, like the coupling issue.

#### You just don't like Foreman and don't want to learn how to use it.

So glad you brought this up, that brings me to the next point.  My contention is time spent learning to do things the Foreman way is largely wasted time that would be much more productively spent learning a better tool that's part of a system more closely aligned with solving problems for our users.

### Accidental Complexity

In his famous 1987 paper entitled [No Silver Bullet: Essence and Accident in Software Engineering](http://worrydream.com/refs/Brooks-NoSilverBullet.pdf), Fred Brooks emphasizes the importance and challenge of grappling with "essential complexity" in software engineering.  *Essential complexity* refers to elements of the software that are complex because the problem domain is complex and cannot be made simpler.  Our need to support dozens of different and constantly evolving workflows on o2 is an example of essential complexity (from an operational perspective).  *Accidental complexity* refers to complexity introduced by accident, caused by the engineers themselves and the tools they've chosen to use to solve the problem.

In Brooks' world view, accidental complexity encompasses problems like writing programs in assembly language.  A programmer will spend a lot of time solving problems related to the details of specifying minute implementation details like moving bits and bytes of data from main memory to CPU registers, and less time thinking about the end result.  He points to several examples, particularly "high-level languages," as advancements that greatly reduced the degree of accidental complexity in software development.  But he also cautions that at some point, a high-level language becomes a burden that increases the intellectual tasks rather than reduces them.

brooks-accidental-complexity-high-level-languages.jpg

#### Foreman is self-inflicted accidental complexity.

The problem we are tasked to solve is to provision and customize computational infrastructure for our users.  Whether Foreman helps or hinders is a wash at best.  It clearly tries to help, but whether it actually does is far from clear.  In theory, Foreman provides an abstract interface that allows us to provision hardware without thinking about implementation details, supposedly giving us abstraction advantages similar to what Brooks describes with High-level languages.  In reality, making decisions about how to allocate and provision hardware is often part of the essential complexity of our job, and in trying to abstract it too much, Foreman gets in the way as often as it helps.

For example, I provisioned web servers with 2 virtual hard disks, with the intent to put the web log files on their own partition.  I expected that adding a second virtual disk during the provisioning process would either create a default volume group and logical volume for the disk, or just leave it alone to be dealt with later (eg by Puppet).  Instead, Foreman just put both virtual disks into a single volume group with the default partition table.  By the time I got to the point where I was deploying services on the web servers, I'd forgotten I'd intended the design to be this way.  I only noticed because I clicked on the "clone build" button to provision a new one, happened to take a look at the hard disk section, and noticed two drives defined there.  So I discovered that all this time, this server's primary partition is composed of two virtual disks for no real reason:

```
[11:43:36]dmf24@app-apache2-prod01.rc.hms.harvard.edu:~
$ sudo pvs;sudo vgs
  PV         VG                        Fmt  Attr PSize  PFree
  /dev/sda2  centos_app-apache2-prod01 lvm2 a--  19.51g     0
  /dev/sdb1  centos_app-apache2-prod01 lvm2 a--  10.00g 40.00m
  VG                        #PV #LV #SN Attr   VSize  VFree
  centos_app-apache2-prod01   2   2   0 wz--n- 29.50g 40.00m
```

So now I have to go dig into the Foreman-specific way of managing kickstart files and partitioning to see how I need to define the configuration to provision these hosts properly (or just give up on the idea of putting end-user application logs on a separate partition).  Instead of helping me make a problem easier, it's just getting in the way.  This abstraction and information-hiding was never actually valuable to me.

And then some abstractions are just flat-out leaky.  Turns out that it's faster to define and boot a VMWare server than it is to update DHCP on infoblox.  This means that newly provisioned vms will often boot up with the wrong IP address, which usually leads to a partially provisioned host with puppet not configured.  Attempting to configure puppet at this point requires manually clearing and re-creating the certs as well as manually dropping a configuration file in /etc/puppetlabs/puppet/puppet.conf.  And that's assuming you noticed the IP issue and have reconfigured the machine to obtain the correct IP.  Alternately, you can log in to VCenter before you provision the host and make sure to power it off before it gets the wrong IP.  Or maybe go click "cancel build" from the foreman interface, then rebuild it after a few minutes.  Sometimes, infoblox needs a restart and you need to go log into that until you can build the host.  If you don't realize this, you'll be stuck in that annoying partial-provisioned state which requires tedious manual steps to resolve.  None of these solutions are elegant or convenient.  All of them [are examples of toil](https://landing.google.com/sre/sre-book/chapters/eliminating-toil/).

If I'm going to be doing manual toil anyway, I'd rather those manual steps be predictable with clear reasons related to essential complexity and have potential to be automated in a robust, leak-free manner in the future, rather than unexpected, chaotic troubleshooting required due to self-inflicted accidental complexity caused by reckless and careless automation.

### Alternatives for Cloud Provisioning

So if not Foreman, then what?  I will admit that as a Puppet reporting tool, Foreman is fine.  You can log into the interface and view efficiently presented reports about the state of puppet runs on the whole infrastructure.  This is a great way to identify individual non-compliant systems that might not be failing in a way that triggers any other alerting tool.  There are pie charts and such.  The interface is clean and readable, with usable URLs and other good design elements (unlike say, ServiceNow).

For baremetal provisioning of o2 infrastructure, we are essentially committed to it at this point.  I may not like it, but unlike virtual and cloud infrastructure, the state of our hardware at Markley changes at a sufficiently slow rate that foreman's problems aren't too substantial of an operational burden.

It would be an unbelievably poor choice to use it for dynamic cloud provisioning, however.  It is already not great at managing VMWare, and we're tightly coupling MORE components to this deficient system.  Anyone who knows me, knows that my bias here would probably be to do rigorous top-down design of an infrastructure specification format in a centralized repository, which we would then implement in decentralized bottom-up fashion with robust and loosely coupled components.  But that is probably a lot of work, so the alternative is to just [use terraform](https://www.terraform.io/intro/index.html).  Instead of adding yet another tightly coupled module to Foreman, we should use a tool specifically designed for managing cloud infrastructure.

The idea that we'd be saving any meaningful time and energy by using GUI-based Foreman is fallacious.  Yes, there would be some up-front cost to learning and implementing a terraform-based system.  But we already have most of the important components (github workflows, continuous integration, command-line comfort, and so on).  And a big chunk of what we don't know, we have to learn anyway no matter what tool we use (how cloud resources work in practice).  There are few if any benefits to centralizing on Foreman.  Foreman centralizes the wrong parts of the infrastructure.  Instead of centralized code and flexible, decoupled components, you have no centralized code and a bunch of tightly coupled components with some built-in automation that is sometimes useful.  Terraform on the other hand is built from the ground up, and is widely used, specifically for the purpose of managing cloud infrastructure.  Foreman's cloud plugins are bolted-on afterthoughts on a system designed for a completely different purpose.

It's depressing that physical hardware systems I worked on roughly a decade ago, both here at HMS and elsewhere, offered a smoother, more elegant IaC experience than our current Puppet+Foreman deployment.  The idea that we are intending to invest even more into Foreman for cloud infrastructure provisioning just seems crazy to me.
