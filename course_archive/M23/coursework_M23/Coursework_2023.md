# Assessed Coursework

## The problem
Please write a programme that solves Sudokus.

The programme should be able to take as input an incomplete grid in some human readable form, and output the completed grid, again in a human readable form.

The code should be simple to use, written in Python (or Python utilising user created C/Fortran libraries with python bindings), and be run-able from the command line.

## Criteria
The goal of this coursework project is for you to demonstrate that you have mastered good software development practices and can utilise the modern tools described in this module to support your code development.  

You will need to demonstrate the following:
- Writing clear readable code that is compliant with PEP8 style (for python)
- Providing appropriate documentation that is compatible with auto-documentation tools like Doxygen.
- The project must be well structured (sensible folder structure, readme, licence etc..) following standard best practice.
- Appropriate and robust unit tests for automatic validation of your code.
- You used appropriate version control best practice, including branching for development and testing, and continuous integration controls to protect "main”.
- Demonstrate robust software development process including: prototyping, profiling and testing of different algorithms/packages, modularity, and validation and error/exception trapping in final code
- The code is portable and reproducible by utilising environment and containerisation tools like Conda and Docker.  The code should be runnable in the container without any effort beyond generating the image.

You will not be marked on:
- The sophistication of your algorithm or performance (beyond some sensible human timescale, i.e., "not hours”) Indeed you are more than welcome to read the wiki on common methods if you want: https://en.wikipedia.org/wiki/Sudoku_solving_algorithms.  Alternatively, you can try to design yours from scratch for fun.  All I am interested in is the creation process, and the quality (in the technical sense) of the final code.  I don't even really mind if it can't solve every starting grid, provided it tells you that it is stuck (rather than hangs or crashes).

## Submission
You will need to provide access to the code repository (GitHub, GitLab, bitbucket etc..) either by making it public, or by adding me as a collaborator if the repository is private. Ideally, the Dockerfile will create the environment and clone the repository into it, with all inputs required to run the project. This should be accompanied by a short report of **not more than 3,000 words** describing the project and its development.  You should ensure your report is logicaly structured and touches on the points mentioned above in the assessment criteria.

