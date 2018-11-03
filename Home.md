Welcome to the CMfind wiki!

CMfind is a program that will *hopefully* make finding Conceptual Metaphors <LINK> (CM) in plain text files. Possible use cases are academic work in Cognitive Linguistics (CogLing), embodied cognition, aesthetics, and computer science (Natural Language Processing (NLP)).

The project began as a capstone research course to employ my recent education in CogLing. The scope of this project is to investigate the current state of automated CM search tools. There is existing software to assist in finding arbitrary phrases (CITE!!!! - AntConc, etc), and even some metaphors (CITE!!! - GitHub), but currently nothing is available for the subset of CMs (if CMs are indeed this and not a superset of all metaphors, but I digress).

Since this was expected, I quickly began a search to find any existing software development platforms that would allow me to combine multiple software packages to accomplish the goal. I chose Google Cloud for multiple reasons:

1. It fully supports the Python programming language, which I am currently beginning to learn
2. It offers free hosting and computation services (Google Cloud, Google App Engine, and NLP APIs (Application Programming Interface) - This allows the heavy lifting (#CMexample) to be done by google and not my home PC
3. It has extensive documentation and tutorial support for their NLP APIs, which is necessary for me as a beginner programmer
4. I am a Google fanboy
5. If successful, this software can easily be exported to a website (I already own AnthonyHersh.org through Google domains and can use Google sites for free) or Android app. #I will likely never learn how to create PC/Mac software)
6. It allows me to eventually publish the software under Creative Commons or MIT license for the Open Source community to freely use.

At this point, I know that if it *can* work in principle, I personally have a roadmap to achieve it. All I have to do is learn how to program, in python, in a Linux environment, and utilize cutting edge Machine Learning (ML) / Deep Learning algorithms. 

Linux

I had some previous experience with Linux command line interface (CLI) and bash scripting. (Bash is the default language for Ubuntu, my chosen Linux distribution. This choice allowed me to utilize a Linux Virtual Machine (VM) and Raspberry Pi to practice with. To shake the rust off my Linux skills I made my Raspberry Pi computer into a home DNS server. Domain Name Service is a protocol that I was already familiar with, so this made getting comfortable with the CLI and bash much easier than it would have otherwise been.

Python

I had recently just begun learning Python at CWRU using the book "Automate the Boring Stuff with Python" by XXXXXX. This was also recommended by the www.reddit.com/r/learnpython and r/python forums. I was able to get about halfway through the book during this project, which has OK news and not-OK news. The OK news is I might know enough to confidently say this software can be written and can be used by others. The not-OK news is that I can't say with confidence that it will work as intended, or that it will make CM searches more efficient. This is fine because the scope of the course was only to establish a quasi proof-of-concept, and making it actually work is more of a Masters / PhD level project, and probably a Computer Science project more than a CogLing project.

CMfind

Google semantic analysis
NLTK with categories
