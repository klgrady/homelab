Several months ago, while meeting up with some friends at an AI summit in Seattle, we discussed how annoying it is to have our media in the cloud (and mind you, all of us at the time worked or had most recently worked at a major cloud provider), and how we all have this burning desire to return to the days of digging around your CD collection or looking through VHS tapes. Only, without the annoyance of physically digging and storing.

Wouldn't it be nice, we said, if we could just serve our own media files at home? Rip what VHS tapes we might still have and be able to watch without a Be Kind Rewind moment? But what was stopping us?

What stopped them were full-time jobs and kids and lives. What stopped me? NOTHING. Nothing, I tell you. Because I am unstoppable. And also maybe a member of the undead with my microscopic need for sleep. And now that we're in The Big Dark here in Seattle, there's even more time to exercise my vampiric nature, staying up all night to mess around with homelabbing.

## Homelabbing Ahoy!
And that's what brings me here today. I pulled out my most recent old laptop, the ASUS that was putting itself to sleep and not awakening without a hard reboot, with its 1TB hard drive and alleged ethernet (spoiler: it does not, in fact, have an ethernet card, which I soon learned). And I have named it Persephone because it's now queen of the underworld (a nod to the overwhelming amount of horror in my media collection).

Persephone was already running Ubuntu on one partition, with a long-unused partition that still had Windows on it (for the super infrequent need to run something that doesn't yet have an open source alternative), but I installed Proxmox and had it take over the whole laptop. I'm pretty sure I rescued all my data from it first, but let's hope I don't wake up in a sweat in six months when I realize I've formatted a bunch of stuff I really needed.

We had a moment or two, Proxmox and I, when I wasn't sure I wouldn't end up yeeting my entire laptop from a tall building, but those were resolved.

1. I confirmed that even though the Proxmox installation appeared to stall at 3% for about ten minutes, it did, in fact, complete successfully. I learned this when I rebooted with the intention to restart installation and ended up with a Proxmox login screen. Wut?
2. I learned the hard way that I do not have ethernet on board. I'd already read that Proxmox isn't super fond of wifi, so I knew I'd need to have a cable running across the room. Alas, wifi was the only option in the networking dropdown during install, so I soldiered on. I got hold of a USB-ethernet connector I plugged into the laptop, reconfigured my network settings, and rallied hard when I finally pulled up the web console from my personal laptop. Huzzah!

## And now, ze music!
Next, I created a virtual machine on Proxmox to run some containers with Podman. I've started with a music library, so I wanted to run it with Navidrome (when I add movies later, I'll likely bring in Jellyfin), so my first container is set up to run Navidrome, with a partition holding the music library. I'll set up a periodic backup to an external SSD later.

Most of my purchased music is in ~~Google Music~~ YouTube, so I went to Google Takeout and requested a dump of all my YouTube content. There's SO MUCH. I didn't realize how much music we had. 11 zip files later...

I installed MusicBrainz Picard (all hail the "Make It So" button) to scan the files and format them properly for Navidrone's ingestion. 

That took a hot minute. I'm still only half done, but the rest should go faster now that I know how little I care that all the tags are just so. Once everything was saved in preferred format, I used rsync to move the files to the music server.

Hit the quick refresh button in Navidrome, et voila! We have a music server!

## Next steps
Next up, Tailscale. I want to be able to access this outside of Casa Grady without opening up ports, and this option seems the most exciting, especially since personal use should keep me in the free tier. Should. *side eyeing my Sleep Token habit*

I will play around with some other options, though. Because science!

Meanwhile, if you're interested in seeing the technical details behind my work, I'm slowly but surely adding any code (including, at some point, IaC -- time to learn OpenTofu now that I have the CloudFormation skills in my rearview) to [Homelabbing repo on GitHub](https://github.com/klgrady/homelab "my Homelabbing repo on the GitHub"). 
