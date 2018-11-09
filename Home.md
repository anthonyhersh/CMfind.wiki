# Welcome to the CMfind wiki!

CMfind is a program that will *hopefully* make finding [Conceptual Metaphors](https://en.wikipedia.org/wiki/Conceptual_metaphor) (CM) in plain text files more efficient. Possible use cases are academic work in [Cognitive Linguistics](https://en.wikipedia.org/wiki/Cognitive_linguistics) (CogLing), embodied cognition, aesthetics, and computer science, specifically [Natural Language Processing](https://en.wikipedia.org/wiki/Natural_language_processing) (NLP)).

The project began as a capstone research course to employ my recent education in CogLing. The scope of this project is to investigate the current state of automated CM search tools. There is existing software to assist in finding arbitrary phrases (Lawrence Anthony's AntConc, etc), and even some metaphors (see links below), but currently nothing is available for the subset of CMs (if CMs are indeed this and not a superset of all metaphors, but I digress).

Since this was expected, I quickly began a search to find any existing software development platforms that would allow me to combine multiple software packages to accomplish the goal. I chose [Google Cloud Platform](https://cloud.google.com/) (GCP) for hosting this project for multiple reasons:

1. It fully supports the Python programming language, with specific tutorials, which I am currently beginning to learn
2. It offers free hosting and computation services (Google Cloud, Google App Engine, and NLP APIs (Application Programming Interface) - This allows the heavy lifting (#example_of_a_CM) to be done by Google and not my home PC or a school cluster
3. It has extensive documentation and tutorial support for their NLP APIs, which is necessary for me as a beginner programmer
4. I am a Google fanboy
5. If successful, this software can easily be exported to a website (I already own AnthonyHersh.org through Google domains and can use Google sites for free) or Android app. (I will likely never learn how to create native PC/Mac software the way SaaS seems to be going)
6. It allows me to eventually publish the software under Creative Commons or MIT license for the Open Source community to freely use
7. The [Little Red Hen Lab](http://www.redhenlab.org/), which uses [FrameNET](https://framenet.icsi.berkeley.edu/fndrupal/), will be working on metaphor detection for the 2019 [Google Summer of Code](https://summerofcode.withgoogle.com/)

In addition to GCP, I found the [Natural Language Toolkit](https://github.com/nltk/nltk) (NLTK), which is "a suite of open source Python modules, data sets, and tutorials supporting research and development in Natural Language Processing."  I also found https://github.com/NLPAssignment/metaphor-detection and https://github.com/chandantr/metaphor-detection, which look like possible candidates for a foundation or inspiration for CMfind. They automate a limited type of metaphor (only Noun-Noun types for the latter source), but should be sufficient as a proof of concept.

At this point, I know that if it *can* work in principle, I personally have a roadmap to achieve it. All I have to do is learn how to program, in python, in a Linux environment, and utilize cutting edge Machine Learning (ML) / Deep Learning algorithms. As of this edit (November 2018) I know some python and environment best practices and can slap together some scripts and do some debugging.

### Linux

I had some previous experience with Linux command line interface (CLI) and bash scripting. Bash is the default language for Ubuntu, my chosen Linux distribution. This choice allowed me to utilize a Linux Virtual Machine (VM) and Raspberry Pi to practice with. To shake the rust off my Linux skills I made my Raspberry Pi computer into a home DNS server. Domain Name Service is a protocol that I was already familiar with, so this made getting comfortable with the CLI and bash much easier than it would have otherwise been.

### Python

I had recently just begun learning Python at CWRU using the book "Automate the Boring Stuff with Python" by Al Sweigart. This was also recommended by the [r/learnpython](https://www.reddit.com/r/learnpython) and [r/python](https://www.reddit.com/r/python) forums. I was able to get about halfway through the book during this project, which has OK news and not-OK news. The OK news is I might know enough to confidently say this software can be written and can be used by others. The not-OK news is that I can't say with confidence that it will work as intended, or that it will make CM searches more efficient. This is fine because the scope of the course was only to establish a quasi proof-of-concept, and making it actually work is more of a Masters / PhD level project, and sort of a Computer Science project more than a CogLing project.

### Google NLP Capabilities

Currently Google Cloud NLP can perform sentiment analysis (positive/negative) and category analysis. This was tested with snippets from Chapter 28 of The Lotus Sutra on [Google's web-based NLP teaser](https://cloud.google.com/natural-language/). Unfortunately, metaphors are not one of the categories, (there's are literal) so unless I create a new algorithm for Google, I had to find something else to perform the actual parsing of metaphors from text. 

### A Wild Metaphor has been Spotted
 
The Stanford Lexical Parser and Metaphor detection extensions were eventually found and utilized. The output for Ch. 28 of the Lotus Sutra using these tools can be seen at [my Youtube page](https://www.youtube.com/watch?v=oziz8hqaLKU). There you will see for yourself how limited this solution is. Future work may actually make this a useful tool, such as adding the following:

"We concentrate on metaphors in the context of two kinds of syntactic relations: subject-verb-object (SVO) relations and adjective-noun (AN) relations, which account for a majority of all metaphorical phrases." - [source](https://www.cs.cmu.edu/~anatoleg/metaphor-acl14.pdf)

This find from Carnegie Mellon University will be used for some of the next phase of this project, adding SVO and AN detection. In addition, FrameNet from Berkeley and Little Red Hen will be added, possibly as an optional feature. In some ways, finding frames is necessary for comparing text translations (for the Lotus Sutra, My PI intends to compare the English and Chinese translations). So, for that purpose the software should find syntactic frames first, then take that output and run it through some implementation of the Stanford parser. That may not work, so perhaps the order of parsing could be the option. For example, you could find all the normal metaphors, THEN run it through FrameNET to find only the ones using light as a metaphor for knowledge.

***

### References / Source code

+ http://www.laurenceanthony.net/software/antconc/

+ Bird, Steven, Edward Loper and Ewan Klein (2009).
Natural Language Processing with Python.  O'Reilly Media Inc.

+ http://www.aclweb.org/anthology/W17-4906

+ http://www.aclweb.org/anthology/W18-0912

+ https://pdfs.semanticscholar.org/f708/ad5789b721ab534d0341a762a6d8572e9de7.pdf

+ https://cloud.google.com/natural-language/

+ https://github.com/nltk/nltk

+ https://nlp.stanford.edu/software/lex-parser.shtml

+ https://github.com/chandantr/metaphor-detection

+ https://github.com/NLPAssignment/metaphor-detection

+ https://github.com/RedHenLab/NLP

+ http://www.redhenlab.org/home/the-cognitive-core-research-topics-in-red-hen/the-barnyard/update-the-framenet-tagger-to-open-sesame