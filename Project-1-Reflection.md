### Overall Reflection
>I had a decently easy time with this project. As per usual, it was a bit time-consuming due to my severe ADHD making me miss certain steps and have to go back and re-configure certain parts of the vyos machines. Most of this was material we've covered in other classes, but using VRRP was new to me. It was interesting to see how that worked and played into the redundancy part of the project. The multitude of problems I had were easily solvable by me paying more attention to what I was doing. It also felt nice to get everything working smoothly after dealing with so many small issues.

### Issues
<ins>Restarting machines</ins>
>Never would've guessed that I have to restart my machines for them to work properly (/s). This is something I really need to do before assuming I did something wrong. I think I forgot to restart my firewalls three times during this project, which led to me spending time trying to fix an "issue" that wasn't there to begin with.

<ins>Numbers are confusing</ins>
>Another issue I constantly have when configuring machines: mistyping IPs. Between the ADHD and dyslexia, I tend to misread numbers a lot more frequently than I'd like to admit. There were multiple times during this project where I put in 10.0.5.2 instead of 10.0.17.2 or typed 10.0.17.16 instead of 10.0.17.106. Bound to be a recurring problem with me.

<ins>TCP</ins>
>This was the main issue I had while working on this project. When I had everything set up, I started testing. When I got to the second test (using tracepath on the xubuntu-lan machine), none of the IPs were showing up. I also realized through this that the machine could ping IPs, but not hostnames. So I painstakingly went back through my vyos configs to see where I went wrong, but found nothing that I could immediately notice. After about an hour of trying to figure out what was wrong, I had a few other cyber students look at my configs. Huge shoutout to Cole for helping me find the issue, which was that I hadn't set the protocols correctly in my NAT rules. The protocols were set to 'tcp' when they needed to be set to 'tcp_udp'. Once I fixed this, everything worked.