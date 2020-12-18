
### `Fall 2020`
---
### Week 1 | `08/31 - 09/06`
---
##### Week was was fun. I enjoyed most of my classes and I felt that I was going to learn a nice variety of cyber related things this year. I definitely procrastinated the work that I had, but in most classes (this one included) I didn't have much due in the first week.
---
### Week 2 | `09/07 - 09/13`
---
##### This week I worked on the milestone 1, where we had to install the new version of eSXI as well as a vyos firewall and an ubuntu box. This doesn't sound like too much, and if I weren't also carefully documenting it all it probably wouldn't have taken as long as it did. Also, I learned a valuable lesson. I was ~ 4 hours into some documentation and reloaded my page accidentally. I had never saved the page at all, as I was just switching between Write and Preview while I was editing. This was frustrating and I lost all that I had worked on that day. Lesson learned.
---
### Week 3 | `09/14 - 09/20`
---
##### I really strived to not procrastinate this week, and so far I'm on track. Today (Monday) got away from me a bit, but I've got nothing due until Wednesday. While this is true, my Wednesday is quite hectic with this milestone being due along with multiple labs in ethical hacking, netforensics, and my capstone. Adding in my position at the Leahy Center, I'm beginning to realize how crazy this year is going to be... what did I sign myself up for. I haven't ran into any major issues with any labs yet that I was unable to overcome, so I don't have too much to comment yet about the technical side of my assignments.
---
### Week 4 | `09/21 - 09/27`
---
##### I didn't do much this week - I damaged my ECU tendon in my right hand pretty badly and had to be seen by UVM orthopedic upper extremities. While this seems very unrelated, this injury made doing school work super difficult so I spent a lot of time resting my hand or doing what I could that didn't involve much typing. On top of having a broken left wrist, I felt pretty useless this week.
---
### Week 5 | `09/28 - 10/04`
---
##### This was an intense crunch because of my injury last week and the amount of work not only in this class but also in FOR-440 and SEC-335. It's all really fascinating and I like learning all these different sides of Cyber, Sysadmin, and Networking tech. I didn't run into any direct issues on this one as the videos are pretty comprehensive and what was left to use to figure out I either had already covered in my documentation previously or found online with little trouble. I'd say I need to be better about not procrastinating but I feel the circumstances I was facing last week can be considered a fair excuse.
---
### Week 6 | `10/05 - 10/11`
---
##### I got nice and ahead this week like I intended on doing the few weeks prior to this. I began working on my scrip on Friday night and I pretty much finished it (minus some error handling and the regular clone option). This gave me such a comfortable amount of time to not think about it that I didn't think about it for too long until it was Wednesday. Then I had a ton of stuff again. Either way, I finished this milestone as well with a pretty solid script that I'm quite happy with. I really enjoy scripting and I like the creativity / satisfaction that comes along with it! I'm excited to see what everybody else has come up with and combining them together to make a high quality cloning script! 
---
### Week 7 | `10/12 - 10/18`
---
##### Week 7 was super cool. We used the script which we wrote last week and built upon it using json reading and added many neat functions within an additional script named utility.ps1. I think I had a breakthrough of understanding this week regarding functions - in my original version of cloner.ps1 (order66.ps1), I built my script out of trees of if statements, making it difficult to utilize a function in more than one spot due to the exit of said function calling another function (etc.). This week I focused on cleaning my cloner script and generalizing some of the functions like error handling and simplifying some variables. In addition, creating the utility functions which intake parameters is REALLY cool and I like that I can essentially create my own commands within PowerShell. Ansible is always fun!
---
### Week 8 | `10/19 - 10/25`
---
##### Well you weren't lying when you warned us that falling behind by even 1 weeks can make our lives extremely difficult. I've finished it and I think what we are doing is really neat and I do enjoy it (even though small things can waste hours of time). My biggest challenge this week was getting the ubuntu server deployed properly and configured properly through ansible. My first hiccup was when I tried using the ubuntu-server iso that you provided us with in the fileshare. I tried creating a generalized base-vm out of this so many times I lost count. I was able to install, download the generalization script from github, modify it for the non-desktop version, then run it. I would then power the box down and take the VM base snapshot. I would then try to clone from that snapshot and every time, the MAC addresses were still linked to the clones even though I tried to generalize, so the DHCP addresses being given to the different clones were all the same. After struggling with this for all of Monday, I opted to using my xubuntu-wan base VM. When I did this, everything seemed to go smoothly until I realized that I had never created a deployer user on that vm, I had only created my named sudo user. Being too scared to mess with that base VM, I created a new VM called xubuntu-blue, generalized it, snapshotted it, then cloned from that. This worked thank God, so I was able to continue on with the configuration of static routes. This was another huge timesink and it was for such a silly reason. In my Ubuntu j2 template, I had forgot to tack on the ".yaml" to the back of the new static IP configuration file being sent to the ubuntu boxes, so ansible would show that everything was successful and remoting into the boxes I could see that the configuration file was there. I failed to notice the lack of the .yaml filetype, but after hours and hours of googling and manually trying to change the IP by modifying that file, it clicked that I just needed to add the file extension. I went and modified my j2 template to include the .yaml file extension, and from then on it all worked great =D!
---
### Week 9 | `10/26 - 11/2`
---
##### Well I caught up, only at the cost of not sleeping this weekend and missing an assignment in FOR440, but now I will do that assignment and ideally finish it only a day late. This milestone was neat and there are a lot of moving parts. I found that the most difficulty I had was with the boxes not having enough RAM and CPU, and they kept timing out during some ansible playbook run attempts. I also spent a good few hours trying to debug an error I was having with my windows-networking.yml playbook, only to realize I was missing a | after the final win_shell task to run the script. Whoops. Now I'll definitely never forget that darn pipe again when I am making playbooks in the future. The other issue I had a lot was with winchocolatey installing software on the workstations. The playbook I have is correct from what I can tell, and it has run successfully, but it will only run successfully once until the winchocolatey server blocks the IP addresses for an hour for making too many requests (error 429). I was unable to figure out how to stop this error, and I feel like there MUST be a way. I know you can internalize all of the pieces of software, but I don't think it is necessary and I think it was probably occurring because it was so many pieces of software and maybe the IP address that chocolatey was blocking was not my specific IP addresses, rather the IP address of the cyber.local default gateway. This is also a guess and I will most likely be asking you about it if you don't mention it next class. 
---
### Week 10 | `11/3 - 11/9`
---
##### This week was a relief. It was still very interesting to use the CSV file and randomly generate the passwords. I didn't run into any substantial troubles other than the simple syntax errors within my playbook and jinja template.
---
### Weeks 11 & 12 | `11/10 - 11/28`
---
##### This milestone we began to use AWS. The biggest issue I ran into when completing this milestone was getting my AWS account suspended by failing to login too many times. I never changed my password so the only thing I can guess that happened was trying to login into my AWS console not using the redirection from AWSEducate. Once this was sorted, the process was quite intuitive (especially after all the PowerCLI) to call and manipulate the instance and other AWS variables. I was unable to get the free domain website working but I did use a Google Domain which I own to redirect to my AWS instance. I have not yet figured out how to actually just create a record stating that that AWS instance has the public name of "Gabenplease.com" (my google domain), but I was able to get this partially working - I demonstrated this at the very end of my 10.2 video.

---
### Week 13
---
##### Milestone 11 was fun as well. We used docker and sshfs (super neat). I am glad we are using docker and I wish we had time for Kubernetes, but Docker Swarm will be super cool as well and I'm sure it will be extremely helpful to learning Kubernetes anyways. My biggist hiccup this week was with adding passwordless SSH for a second account on my Ubuntu Server 20.10. This was an issue because I was doing it through ansible, and initially I tried creating the .ssh folder to push my public key to using a user which did not have permissions to edit another user root directory. I then tried running the ansible playbook with "become: true" and it worked, but passwordless SSH would not still not work. I discovered it was because when the directory was created as root, the permissions did not allow for the account to actually read the SSH key I had placed inside the directory. I used `chown` to change the directory ownership to the proper user, then it worked! SSHFS was also super cool. 

---
### Week 14
---
##### This milestone we sweet. I like Docker and it seems super handy. I have used it previously but didn't fully understand how the networking worked for it so this was super helpful. I also never realized that docker-compose.yml files were just docker scripts essentially. Now that I am comfortable with the .yml file format, making docker-compose.yml files was intuitive and I understood it pretty well. I didn't run into any issues on this milestone.

---
### Final Week
---
##### Docker Swarm is really neat. I can see how it is very powerful and can essentially act as a load balancer of a sort. At this very moment it is difficult to think up other use cases for this but I'm sure there are tons that exist and I will recognize them as I come across them in the future. This was one of the coolest classes I have taken and I have really grown to like using ansible and think that scripting is not only extremely useful and cool, but also very satisfying and fun! I think I may try to go figure out Kubernetes now that I have this bit of experience with Swarm. I see a ton of job postings asking for experience with Kubernetes and Docker Swarm, so I think this would definitely be a good subject to become intimate with. Thank you for the awesome semester Devin!