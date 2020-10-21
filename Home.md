# Plagiarism Checker
### A utility to detect code plagiarism

***
### About PlagiarismChecker

Plagiarism-checker is a utility that checks if the given code is plagiarised from other sources on GitHub. This is done using the GitHub API.
The input code is segmented into useful sections and searched through GitHub, and the results are accumulated to calculate the plagiarism. All the sources found are also reported.
Finally using an algorithm, individual scores of segments are accumulated, and the overall plagiarised score is also reported.

### Tech stacks

The front end uses react and back end uses Django/Python to interface with the GitHub search API.

Server Code: [plagiarism-checker-server](https://github.com/avikumar15/plagiarism-checker-server/)

### Setup

Refer to the [readme](https://github.com/ElzaCS/plagiarism-checker-frontend/blob/master/README.md) for instructions to set up.  

### Contributing

Before you start contributing, please read the [contributing guidelines](https://github.com/ElzaCS/plagiarism-checker-frontend/blob/master/CONTRIBUTING.md) and the [code of conduct](https://github.com/ElzaCS/plagiarism-checker-frontend/blob/master/CODE_OF_CONDUCT.md).  

### About DWoC

<a href="url"><img src="https://camo.githubusercontent.com/1ba815f1289125317c999a059ec95bfa5cba3894/68747470733a2f2f696d6775722e636f6d2f544c78357273762e706e67" height="180" width="600"> </a>

DWoC is a winter-long program organised by [Delta Force](https://delta.nitt.edu/), the coding club of NIT Trichy. With an aim to support and improve the culture of open-source software around us, this serves as a platform for young student developers (or even starters) to hone their technical skills by working on projects of their interests. We hope this encourages collaborative experiences and allows students from all backgrounds to contribute to quality technical projects from diverse fields. 
For more information, visit [DWoC](https://dwoc.io/)
