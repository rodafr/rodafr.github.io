+++
title = 'My first 20 years in IT'
date = 2027-01-01T12:59:56+01:00

tags = ["work", "linux", "personal"]
+++
**I don't** have a computer science degree. In fact, I've never been particularly good at studying or even learning through purely theoretical means, and at one point I dropped out of university to play music and tour with my band.
So how did I get into the industry?

I have always had an interest for computers, having been exposed to them from an early age through my father's work. I spent a good part of my teens and twenties online (on IRC and forums) and most of my social circle still are friends I originally met there.
I had several machines running at all times, not just Windows but also Linux running on an old Thinkpad, providing bots for our IRC channels.

But when I wondered what to do with my life, the in hindsight obvious answer of programming was somehow not easy to find. I tried different directions before settling with the realization that I should do something practical with computers. I wanted to start "on the floor" somewhere and work my way up, so to speak.

### 2006

**I found** a one-year program at a private academy offering a set of certifications relevant for work in IT operations. That's how I became a certified Windows Server 2003 and Windows XP professional. A very coveted title, for sure. I also got the CCNA (Cisco certified network associate) diploma. We were supposed to get more certifications, but the academy went bankrupt before we could complete all the training ...
With these pricey (but also worthless, in a way) papers associated with my name it would still take some time before I landed an IT job.

### 2007

**My first** real job was in electronics production. I have made thousands of AutoPass devices. These are the ones you stick inside your windshield to automatically pay road tolls. I've made even more RFID hotel door locks. Very possibly one you've used sometime. Soldered countless contacts. Potted and UV cured a shitload of components. (On particularly nice days the most effective way was to simply place the trays outside in the sunlight.) I even got the opportunity to build computers for use in ship navigation.

### 2008

**After a year** of that, I finally landed my first IT job. Truth be told I'd had some short contracts doing mass installs on servers, laptops, etc. with the company my father worked for. I even interviewed with them for a real position. Didn't get an offer. So much for nepotism. No, the job I got was by pure chance.
The recruiter hadn't understood what the job really entailed, so they thought my experience in electronics was relevant. It was not. The job was actually testing and QA (Quality assurance) for the largest bank in the country, specifically in their insurance and pensions department. The system in question handled government mandated pensions and a way to invest part of your pension pool in funds.

I quickly got the hang of the job and found I had a knack for it. I was fast and accurate. Even pedantic at times. This was back when we still thought the waterfall method worked, so specs were written and handed to the devs. They implemented the requirements as well as they could, then, just before the scheduled bi-annual release, QA got our hands on the new version. We validated the implemented functionality against the same specs the devs got. At first we did functional testing manually, against a black box. (I.e. no insight into the code. This was by design.) I got my ISTQB (International Software Testing Qualifications Board) certification. We started automating later, around the time I specialized in performance testing.

Part of the workload was heavy and slow ingestion of large amounts of financial data. I did well in this niche and became part of a task force of specialists who handled these runs monthly or whatever the frequency was. So I got my first experience doing real operations work against a live production environment after hours. I started working closely with ops during deployment and incidents.

Then, after three years, right before Yule, my contract didn't get renewed. Accenture had pounced in and my job was outsourced to India. I was laid off ...

### 2011

**I looked** for a new job in my hometown, but found nothing of interest, really, so I considered moving to Oslo. I was associated with a consulting agency at the time and they got me a couple of interviews for operations jobs. Things went well and I actually got offered both positions. After some deliberation I went for it. Accepted the most interesting job and packed my stuff and moved.

The job I got was with a company contracted with serving the hub of Norway's digitalization of governmental services. All the agencies, departments and directorates reported to this hub, and I was in charge of maintaining and creating these integrations, as well as closely following up any hiccups and errors. This was all MS BizTalk based. Once a year we got the batch files containing the tax returns for every adult citizen of Norway. My experience with running heavy loads got me in charge of reading these files into the system as well.

All in all I liked this job. I felt like an expert, on top of my tasks, closed the most tickets out of anyone there. Then, the company was bought by American venture capitalists. The C-suite started bragging about how they opened a pro forma office (i.e. just a P.O. box) in the Baltics to "save money on licence fees". They thought this was a really clever and good way to do business and not a fucking disgusting way of sleazing out of paying taxes and fees to the country that gave them health care, education and social security. I handed them my resignation shortly after. I had worked there for three years at that point. Now, the public sector called.

### 2014

**I had landed** a job at the University of Oslo. Still in operations, but more generalized this time. I did a bit of everything: I first became a MS SharePoint administrator, then a MS SQL database admin. We worked closely with professors and the different departments, giving them the software they needed for experiments, questionnaires, and other sciency stuff. After a while I got involved in the creation of a sector wide Active Directory federation project too, so I was a domain admin.
I also did some work associated with an HPC (High performance computing) cluster specialized for sensitive data, and later even some facility management software.

Quite interesting all in all, but something was missing. I wanted to feel like a specialist again and dive deep into a niche. Also, close to ten years in Oslo was beginning to feel like enough and I started to look for work back home.

### 2020

**I got an interview** for a QA position at Norsk Helsenett, a state-owned company providing infrastructure for the health care sector, both physical networks, data centers and, increasingly, services connecting and enabling data sharing between state and privately owned actors.
For some reason I was quite nervous before this interview, but it went well and I got hired.

I started with a team who was responsible for the most legacy, and foundational, system the company owns. It was an old, monolithic Dotnet application. The team did git flow, a couple of releases per year, and had a separate QA team within the dev team. Operations was separate.
Although this was a familiar setting for me, things had changed in the last ten years, and the level of automation was, thankfully, much higher. We still did a bit of manual functional testing, though. I quickly got the tasks related to automation and load testing.

The year was 2020, mind you. I started the job February 1st, and the entire country, and world, closed down mid March. Six weeks into a new job, I was sequestered to the home office, and it would last a couple of years. During this period I discovered that the suite of about 500 automated tests provided little to no value. A random assortment of 70-80 tests failed each run. The tests mostly duplicated existing unit and integration tests. The existing performance tests were not much better. I championed ditching the expensive to maintain and brittle test suites and replacing them with a handful of more thoughtful tests, and a new set of load tests. I started writing a new load testing suite in Scala.

At the same time we modernized everything. Development practices, the application architecture, the organization, everything. We turned to a more DevOps minded team. We were all given the title "developer". We started separating out verticals from the monolith, turning them into containerized microservices. When it was time to reimagine the end-to-end tests I found a testing framework written in Go. I did some modifications to it, and quickly realized this was a language I felt a lot more comfortable with than C#. I also wrote a super simple static site web service using Go. I wanted more, but I didn't want to leave the company. So I applied for a transfer.

### 2024

**After a short while** an opportunity arose. I would get to start my own team. Being the sole developer on the team, and having a product owner willing to challenge the status quo, we decided to use Go exclusively for the new service(s) we were to create. I delivered a proof of concept system quickly. Then they wanted more. We were to modernize an old service that had stagnated, so we hired a consultant. The old service was about 75% ready and written in Dotnet again. Some central functionality was missing in order to make the system production ready. I architected a set of microservices to make this happen.

A Go service for authentication and authorization, and TLS. Another service handling the audit trail. Another one handling sharing data with the rest of the organization (through Kafka). I wrote and shared my work as libraries other teams could build on. All this meant the core Dotnet service could be reduced to something very simple, not doing anything essential to production readiness. Honestly I wouldn't trust it to, either. The consultant was tasked with doing the absolute minimum to get the old service deployable, while I focused on the support systems around it. Then, after going live, we would rewrite the core service in Go.

So we needed more manpower. We did some rounds of interviews and after a lot of rejections got hold of two great devs. We let the consultant go, and started rewriting the core in Go.
I focused heavily on modern development practices, we did a lot of pair programming. We did trunk based development. We deployed single services with backwards compatibility with the other microservices through expand-and-contract. I'd dare say we were agile. Or even an XP (Extreme programming) team. At one point I even got the whole division of 2-300 people to go along with dedicating an entire three-week sprint to pair programming.
Meanwhile, AI started to make it's way into everyone's workflow. We did some experimentation with AI, but found it didn't live up to our expectations. Yet.

After a little while, we went live alongside the old service and everything looked great. The old system could finally get nuked forever. There was cake.
At the same time as this happened, we were given responsibility for developing another service. A lot of the components from the first couple of deliveries we made could be reused with minimal effort, due to their modular design. As time went on, I found that all the work with the new service had turned into interviewing users and clinicians, trying to figure out what we were to create in the first place. All our time was spent in meetings or in Miro. I realized this was not what I want to do all day every day. I wanted to work closer to operations.

### 2026

**So**, after six and a half years at NHN, I sought out an internal transfer once more. There was a team in another division in need of a replacement for a key hired dev who was leaving ...

"The Container Team" is responsible for providing infrastructure in the form of Kubernetes clusters to all the product teams in the division I used to be part of. We write Kubernetes operators to automatically provision virtual networks, virtual machines and Kubernetes clusters. This stack runs on our in-house datacenters, but one of the main points is that we provide abstractions on top of, and are able to move between, external cloud providers if need be. Or we can create hybrid clouds.

My new responsibility is to take this solution from v0, apply what we've learned and create an improved, more stable version. There are still some blind spots and some manual intervention needed today. All the while hundreds of live, critical health care services are running atop this infrastructure. Among them are Helsenorge.no, the main public-facing health care contact point for citizens, and every other service NHN provides.

There is quite a bit of pressure to deliver.

And in the meantime AI has made leaps and bounds of progress, most of it in the last half of 2026.

Can we even imagine a future without AI?

### 2027

**Twenty years** has passed since I was ready to start working in IT.
I was given an opportunity by pure chance, and I'd say it worked out well for me overall.

One thing that has always bothered me about my career is that I got pulled into a world where Microsoft had total dominance. I've been interested in FOSS (Free, open source software) for most of my life, but felt that I had to compromise on my beliefs to get work.
Having to use Windows (or Mac) ended last year, as I now daily drive Arch Linux for work as well as personally. 2026 was the year of the Linux desktop.
We still use Github for our open source code at work, and this blog is hosted there (for the time being), but I've largely moved to Codeberg for my personal stuff.

Will 2027 be the year of no more compromises?
