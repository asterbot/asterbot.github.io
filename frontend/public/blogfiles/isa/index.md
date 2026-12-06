I want to write about what it was like to be on the teaching side at UWaterloo. I often call this experience one of the most influential experiences in my early career and I fondly look back to it. For a long time it was my favorite co-op experience and I really miss teaching.

First things first: I was working in a role called **ISA (Instructional Support Assistant)**. If you haven't heard that term before, it's the term UWaterloo uses for **undergraduate** TAs in the CS department. This role invovled me working directly with students, conducting office hours helping them in assignments/labs and generally being their primary point of contact for any issues or questions they had.

I was teaching a course with the code [CS136L](https://uwflow.com/course/cs136l) and often helping out with [CS136](https://uwflow.com/course/cs136). These courses are there to help first years get familiar with C programming, using some basic data structures and algorithms, and the lab course is to help students get better at learning some very important tools for being a good developer (eg. bash, Makefiles, debugging tools, C/C++ preprocessors kinda stuff) and in my opinion that sets students up for success if they take the course seriously enough. 

## Teaching?? Aren't you a SWE?

Well, yes! I won't pretend like I did this job because it was my first choice, and I didn't take this out of necessity of having a co-op, because that WAS a factor. But on the other hand, I was weirdly excited about this long before I got the job! I was always curious how the teaching staff operated, what its like to be on the teaching side and what kinds of opportunities that presents. I'm really happy to come out of that experience not only a more confident person, but a better developer and software engineer and I'm so happy this was my first co-op. This experience proved itself to be beyond invaluable and it fundamentally changed who I was.

## Thoughts on teaching

In terms of teaching things in Math/CS, I feel like a big part of learning these kinds of subjects is being able to feel like you could've discovered it by yourself. I really love the "aha!" moments I get when I figure something out which I found relatively complex, and that's the kind of experience I hope I was able to give the students I taught (shoutout 3B1B!). I think one tangible outcome of this was that I was able to see how often I was able to get students to the point where they understand the solution, and it was a great feeling! I also felt like many students were very candid and open with me about how well they understood things, which made it really fun to help them. I really enjoy being able to help people that way and it was overwhelmingly amazing to see the kind of impact I had on them!

## Is teaching going to be in my future?

I've given this a lot of thought since I did this, and I've come to the realization that this is my calling. I think I will eventually return to academia, but not for a LONGG time. I want to first work in the tech industry until I feel satisfied with the impact I've made wherever I work, and after I retire from the industry I ***will*** return to academia. That's a promise to myself, and writing it here I'm etching it in the internet forever. 

From my perspective, being a professor looks really awesome and after I got a glimpse of what being on the teaching side of university is like, I realized it is what I enjoy more than any kind of industry experience I could gain. Can't wait to return

## Non-teaching things I did that co-op

I want to talk about how this was also a pretty software *development* heavy co-op. UWaterloo uses an auto-grading system to mark student submissions (aka [Marmoset](https://marmoset.cs.umd.edu/)) in the lab and in the course, where the students submit their solution files to the university servers and some grading scripts assign them a score. 

Before I *worked* on this system I was really fascinated by the system. When I saw the system from a student's perspective, the experience was so easy! You just submit a file, and within a few minutes you get back a result telling you your exact score by some test cases they ran! Now that I have way more software development experience under my belt, it doesn't seem THAT fancy but back in first year it seemed really REALLY cool to me. I can't really explain why.

The way a lot (but not all) grading scripts worked was basically:
```bash
#!/bin/bash

STUDENT_SUBMISSION=...
SAMPLE_SOLUTION=...

for test in ${TESTS}; do
    run $SAMPLE_SOLUTION $test > expected.txt
    run $STUDENT_SOLUTION $test > student.txt
    CORRECT=$(diff expected.txt student.txt)
done
```

### Your experience is what YOU make of it! 

The thing I want to emphasize here is that even though I went into this co-op thinking I will be mostly teaching, I was pleasantly surprised by how much I got to work with developing software and for this system and I'm really grateful I got the opportunity to do so. 

It's not always that you enter a job and end up doing the thing you were manifesting, but in this case I was able to. I really badly wanted to some good software development, so I made myself important enough in the instructors eyes. I kept taking initiative to fix bugs and improve the system as a whole; and once they began trusting me they kept assigning me more work related to it. These things weren't technically part of my job responsibilities at the start, but I'm so glad I took that extra initiative to do so and it taught me the importance of taking that step: ask, and you'll get it! You never know what kinds of opportunities await. Not only did I get the chance to work on the marmoset system, I also got to:
- Create a new lab question! I proposed an idea for a new question, created drafts for the question, got it verified and formalized by instructors, and was responsible for creating the entire setup on marmoset so that it could be auto-graded
- Created features in the web page where students can see their marks in the course and for individual components
- Migrated the entire system to a better version-control system and created many scripts/documents to help manage it

None of these were part of what I thought I'd do going in, but it's what made the experience worth it and it's the parts I'll remember. I even got to a point where some instructors were setting up meetings with *me* to understand how the system works, which felt kinda insane at the time. 

Looking back, all of this feels obvious to me: of course I need to take the initiative to get better work! After having worked more co-ops/internships it is blatantly obvious to me, but keep in mind this was very early in my career! I will say this realization really shaped how I approached my future opportunities, and it's hard to say this would've hit me this early in my career had I not gone into being an ISA.

## Random memories

A bit more context: ISA's are a part of this group called the Instructional Support Group (ISG) which is the team at UWaterloo which handles logistics for running a lot of courses. They have [ISAs](https://uwaterloo.ca/computer-science-instructional-support-group/about/instructional-support-assistants) (which is the role I worked) and I loved interacting with all other ISAs and doing a lot of fun social events! A lot of them from my term (including me, as of writing this blog) are on [this website](https://uwaterloo.ca/computer-science-instructional-support-group/about/instructional-support-assistants) (try to find me!). These pictures came to be since we were doing a photoshoot for the ISG website

This is one of the pics from that photoshoot!

![](https://uwaterloo.ca/computer-science-instructional-support-group/sites/default/files/styles/uw_is_ig_x_large/public/uploads/images/25.png?itok=pYQOX6XO)

Thank you for reading! 
