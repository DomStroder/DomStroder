# Dominic Stroder

IT support and server administration · Del City, Oklahoma

I run a Proxmox server at home that hosts my small web business, Stroder Web Services, including a paying client's site. I'm looking for help desk, desktop support and data center work.

## At a glance

- **Server:** a Minisforum mini PC (Intel i5-12600H, 1 TB NVMe) running Proxmox, with 12 Linux containers, one job each (Nov 2026).
- **Websites:** each one goes out through its own Cloudflare tunnel. No router port is open for any of them.
- **Backups:** nightly, three copies (on the host, on an external drive, and encrypted offsite), with one site restored and tested every week.
- **Write-ups:** six postmortems, four runbooks and seven decision records, all in my [homelab repo](https://github.com/DomStroder/homelab).
- **Learning:** CompTIA A+, in progress.

## How I got here

It started with a Minecraft server for friends, on rented hosting. I liked the idea of running my own server, and in March 2026 I set one up on an old laptop. When the laptop couldn't keep up, I moved to a low-power mini PC running Proxmox.

On the AI side, I started out talking to Gemini about investing. The more I worked with AI, the more I got into it. I moved to Claude, then found Claude Code, and used it to build my business website and automate my server.

## How I work

I didn't just do what everybody says is the best. I did what was best for what I have, how much money I have and the circumstances I'm in. I didn't want to pay long term.

When I started, I was typing out the commands myself, copying and pasting code and working in the terminal. Then I set up SSH keys, remote access and the connections between my machines, so I don't have to go into each one and do it all by hand. I work full shifts and don't have the time to type everything out, so I automated a lot of the processes. Now I can just say what needs doing, and it gets done.

I always think somebody probably knows something I don't.

## Where to start

- [Homelab repo](https://github.com/DomStroder/homelab): system map, runbooks, postmortems and decision records
- [Fiber outage postmortem](https://github.com/DomStroder/homelab/blob/main/docs/incidents/2026-11-11-fiber-outage.md): every site down for almost five hours, and the standby copies I set up that same night
- [VPN rules wiped](https://github.com/DomStroder/homelab/blob/main/docs/incidents/2026-12-06-vpn-rules-wiped.md): an update quietly broke remote access, and the check I added because of it
- [stroderwebservices.com](https://stroderwebservices.com): my business site, hosted on the server above
- [LinkedIn](https://www.linkedin.com/in/dominic-stroder-472503406)
