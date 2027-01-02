---
layout: syllabus
tags: [syllabus]
permalink: /
title: "CS375: Software Engineering"

    
info:
  course_number: CS375
  course_sections: 
  - section: "A"
  course_title: "Software Engineering"
  credit_hours: "4 Semester Hours"
  course_homepage: "https://www.billmongan.com/Ursinus-CS375/"
  class_notebook: https://ursinuscollege365-my.sharepoint.com/personal/wmongan_ursinus_edu/Documents/Class%20Notebooks/CS375%20Spring%202025
  teamshelproom: https://teams.microsoft.com/l/channel/19%3AYlwiq3gdUgkGHpdG32JhKwdn2zIYZE4QOLqUF5U2rEU1%40thread.tacv2/?groupId=f2920d68-3bf2-4d1d-a726-e10f577ac5ab
  ical: files/CS375.ics
  course_prerequisites: "A grade of C- or higher in CS-271"
  course_start_date: "2025/01/20"
  course_end_date: "2025/05/07"
  course_description: "Topics integral to the design, implementation and testing of a medium-scale software system combined with the practical experience of implementing such a project as a member of a programming team. Use of the Unified Modeling Language (UML) for software design. Prerequisite: A grade of C- or higher in CS-271. Offered in the spring semester. Three hours per week. Four semester hours. (Q.)"
  welcome_message: "Welcome to CS375!" 
  questions: |
    Specifically, we will collectively consider questions like:
    <ul>
    <li>How can we organize large distributed software teams so that everyone can work together efficiently?</li>
    <li>How can tools help us to organize our code?</li>
    <li>How do we develop software systems that are easy to maintain and improve?</li>
    <li>How can we ensure that we are developing systems that both work correctly and satisfy user needs?</li>
    </ul>    
  class_meets_days:
    isM: true
    isT: false
    isW: true
    isR: false
    isF: true 
    isS: false
    isU: false
  class_meets_locations:
  - section:
    - day: "M"
      starttime: "10:00 AM"
      endtime: "10:50 AM"
      place: "PFA 107"
    - day: "W"
      starttime: "10:00 AM"
      endtime: "10:50 AM"
      place: "PFA 107"   
    - day: "F"
      starttime: "10:00 AM"
      endtime: "10:50 AM"
      place: "PFA 107"
  midtermexam: 
    - mdate: "TBD"
      mstarttime: "TBD"
      mendtime: "TBD"
      mroom: "TBD"      
  finalexam: 
    - fdate: "2025/05/10"
      fstarttime: "1:00 PM"
      fendtime: "4:00 PM"
      froom: "Regular Class Period"
  late_penalty_per_period: 10
  late_penalty_period: "day"
  deliverable_lock_days: 10
  banner: |
    <div style="width: 100%; display: table; border-collapse:separate; border-spacing:5px;">
    <div style="width: 100%; display: table-row;">
        <div style="display: table-cell; padding:5px; width:33%;">
            <a title="Aflafla1, CC0, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Iterative_development_model.svg"><img width="100%" alt="Iterative development model" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Iterative_development_model.svg"></a>
        </div>
        <div style="display: table-cell; padding:5px; width:33%;">
            <a title="Trashtoy, Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:UML_class_diagram_example.svg"><img width="100%" alt="UML class diagram example" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/UML_class_diagram_example.svg"></a>
        </div>
        <div style="display: table-cell; padding:5px; width:33%;">
            <a title="Ayalshi, CC BY-SA 3.0 &lt;https://creativecommons.org/licenses/by-sa/3.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Agile_testing_process_by_ayal_shimoni.png"><img width="100%" alt="Agile testing process by ayal shimoni" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Agile_testing_process_by_ayal_shimoni.png"></a>
        </div>
    </div>
    </div>
    
instructors:
- name: William Mongan
  title: Professor
  email: wmongan@ursinus.edu
  phone: "610-409-3410"
  office: "Pfahler Hall 101L"
  webpage_url: "http://www.billmongan.com"
  picture: https://www.billmongan.com/images/profile.png
  officehours:
  - day: "M"
    starttime: "11:00 AM"
    endtime: "12:00 PM"
    location: "Pfahler 101L"        
  - day: "W"
    starttime: "11:00 AM"
    endtime: "12:00 PM"
    location: "Pfahler 101L" 
  - day: "R"
    starttime: "10:00 AM"
    endtime: "12:00 PM"
    location: "Pfahler 101L"     
  - day: "F"
    starttime: "11:00 AM"
    endtime: "12:00 PM"
    location: "Pfahler 101L" 
    
textbooks:
- title: "Design Patterns Explained"
  authors: "Alan Shalloway and James Trott"
  edition: "2nd Edition"
  isbn: "978-0321247148"
  link: false
  isrequired: false 
  freelyavailable: false
- title: "The Mythical Man Month"
  authors: "Frederick P. Brooks, Jr."
  edition: "20th Anniversary Edition"
  isbn: "978-0-201-83595-3"
  link: false
  isrequired: false 
  freelyavailable: http://www.cesarkallas.net/arquivos/livros/informatica/Addison.Wesley.The.Mythical.Man-Month.Essays.on.Software.Engineering.20th.Anniversary.Edition.pdf
- title: Software Enginering Lectures
  authors: Bauhaus-Uni Weimar
  edition: "CC NC-SA 4.0 Licensed"
  link: https://github.com/floe/software-engineering
  isrequired: false
  freelyavailable: https://www.youtube.com/playlist?list=PLjEglKdMOevU2STTGq79duxTXDFuO-k1H
  
objectives:
- objective: "To gain perspective into software engineering best practices that enable teams to work together efficiently"
- objective: "To develop software that is usable, scalable, and maintainable"

goals:
- goal: "To use version control systems such as git to manage software repositories"
- goal: "To design user stories that capture the functional requirements of a software system"
- goal: "To develop and implement a code test plan with good code and control flow coverage"
- goal: "To develop and implement a user acceptance test plan"
- goal: "To document a software system for both end-users and other developers"
- goal: "To work efficiently on a software team according to software engineering best practices"
- goal: "To identify, assess, and mitigate common software security vulnerabilities (such as the OWASP Top 10) throughout the software development lifecycle"
- goal: "To design, develop, test, implement, document, and present a non-trivial software system"

grade_breakdown:
- category: "Software Requirements Report (including the Project Concept)"
  weight: "10%"
- category: "Objects/API Summary"
  weight: "10%"
- category: "Software Test Plan"
  weight: "15%"
- category: "User Manual and Technical Documentation"
  weight: "15%"
- category: "Final Presentation"
  weight: "15%"
- category: "Peer Review"
  weight: "10%"
- category: "Homework Assignments"
  weight: "10%"
- category: "Class Participation and Quizzes"
  weight: "5%"
- category: "On-Time Submissions"
  weight: "10%"

letter_grades:
- letter: "A+"
  range: "96.9-100"
- letter: "A"
  range: "93-96.89"
- letter: "A-"
  range: "89.5-92.99"
- letter: "B+"
  range: "87-89.49"
- letter: "B"
  range: "83-86.99"
- letter: "B-"
  range: "79.5-82.99"
- letter: "C+"
  range: "77-79.49"
- letter: "C"
  range: "73-76.99"
- letter: "C-"
  range: "69.5-72.99"
- letter: "D+"
  range: "67-69.49"
- letter: "D"
  range: "63-66.99"
- letter: "D-"
  range: "59.5-62.99"
- letter: "F"
  range: "0-59.49"  

schedule:
  - week: "0"
    date: "1"
    title: "Course Overview"
    link: "https://www.billmongan.com/Ursinus-CS375-Overview"
    deliverables:
      - dtitle: "Homework Assignment: Warmup Handed Out"
        dlink: "./Assignments/Warmup"
        points: 10
        rubricpath: "_pages/Assignments/asmt-warmup.md"
  - week: "0"
    date: "2"
    title: "Introduction"
    link: "./files/software-engineering/01-introduction.pdf"
    deliverables:
      - dtitle: "Participation: Pre-Assessment Handed Out"
        dlink: "./Assignments/Participation/PreAssessment"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/Participation/participation-preassessment.md"
  - week: "1"
    date: "0"
    title: "Software Project Brainstorm"
    deliverables:
      - dtitle: "Software Requirements Report: Project Concept Handed Out"
        dlink: "./Project/Requirements"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-requirements.md"
    readings:
      - rtitle: "MMM Chapter 16"
        rlink: false
  - week: "1"
    date: "1"
    title: "Software Team Formation"
    deliverables:
      - dtitle: "Homework Assignment: Warmup Due"
        dlink: "./Assignments/Warmup"
        points: 10
        rubricpath: "_pages/Assignments/asmt-warmup.md"
  - week: "1"
    date: "2"
    title: "Version Control with git"
    link: "./files/software-engineering/02-git-oop.pdf"
    deliverables:
      - dtitle: "Participation: Pre-Assessment Due"
        dlink: "./Assignments/Participation/PreAssessment"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/Participation/participation-preassessment.md"
      - dtitle: "Homework Assignment: git Handed Out"
        dlink: "./Assignments/git"
        points: 100
        rubricpath: "_pages/Assignments/assignment-git.md"
  - week: "3"
    date: "0"
    title: "From Waterfall to Agile"
    link: "./files/software-engineering/04-software-processes.pdf"
    deliverables:
      - dtitle: "Software Requirements Report: Project Concept First Draft Due"
        dlink: "./Project/Requirements"
        points: 21
        rubricpath: "_pages/Project/project-requirements.md"
        rubricsection: first_draft
  - week: "3"
    date: "1"
    title: "Stakeholder-based Design"
    link: "Activities/liascript-stakeholderdesign.md"
    liapage: true
    deliverables:
      - dtitle: "Software Requirements Report: Full Report Handed Out"
        dlink: "./Project/Requirements"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-requirements.md"
  - week: "3"
    date: "2"
    title: "Agile Methods: User Stories"
    link: "./files/software-engineering/05-agile-methods.pdf"
    deliverables:
      - dtitle: "Homework Assignment: git Due"
        dlink: "./Assignments/git"
        points: 100
        rubricpath: "_pages/Assignments/assignment-git.md"
      - dtitle: "Homework Assignment: Standup Reflection Handed Out"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
  - week: "4"
    date: "0"
    title: "Gantt Charts and the Critical Path"
    link: "Activities/liascript-gantt.md"
    liapage: true
    readings:
      - rtitle: "MMM Chapter 2"
        rlink: false
    deliverables:
      - dtitle: "Software Requirements Report: Project Concept Due"
        dlink: "./Project/Requirements"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-requirements.md"
  - week: "4"
    date: "1"
    title: "Requirements Engineering"
    link: "./files/software-engineering/12-requirements-engineering.pdf"
  - week: "4"
    date: "2"
    title: "Software Architecture"
    link: "./files/software-architecture/software-architecture.pdf"
    readings:
      - rtitle: "Mongan, Re-Engineering a Reverse Engineering Portal to a Distributed SOA"
        rlink: "https://web.archive.org/web/20210927023306/https://www.cs.drexel.edu/~spiros/papers/ICPC08.pdf"
      - rtitle: "AI in the Software Development Lifecycle"
        rlink: "Tutorials/AISDLC"
  - week: "5"
    date: "0"
    title: "UML Class Diagrams"
    link: "./files/software-engineering/03-uml-testing.pdf"
    deliverables:
      - dtitle: "Software Requirements Report: Full Report Due"
        dlink: "./Project/Requirements"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-requirements.md"
      - dtitle: "Objects/API Summary Report Handed Out"
        dlink: "./Project/Design"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-design.md"    
      - dtitle: "Homework Assignment: Standup Reflection Due"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
    readings:
      - rtitle: "Mongan, RFID for Continuous Biomedical Monitoring"
        rlink: "https://dl.acm.org/doi/pdf/10.1145/3054977.3055002?download=true"
  - week: "5"
    date: "1"
    title: "Design Patterns"
    link: "./files/software-engineering/06-design-patterns-intro.pdf"
    deliverables:
      - dtitle: "Participation: First Self-Assessment Handed Out"
        dlink: "./Assignments/Participation/SelfAssessment"
        points: 10
        submission_types: "written"    
        rubricpath: "_pages/Assignments/Participation/participation-selfassessment.md"
    readings:
      - rtitle: "DPE Textbook"
        rlink: false
  - week: "5"
    date: "2"
    title: "Design Patterns (Continued)"
    link: "./files/software-engineering/07-design-patterns-2.pdf"
  - week: "6"
    date: "0"
    title: "User Acceptance Testing"
    link: "./files/software-engineering/11-testing-ci.pdf"
    deliverables:
      - dtitle: "Objects/API Summary Report First Draft Due"
        dlink: "./Project/Design"
        points: 21
        rubricpath: "_pages/Project/project-design.md"
        rubricsection: first_draft
  - week: "6"
    date: "1"
    title: "Unit and Output Testing"
    link: "Activities/liascript-testingcodecoverage.md"
    liapage: true
    deliverables:
      - dtitle: "Software Test Plan: Test Plan Handed Out"
        dlink: "./Project/TestPlan"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-testplan.md"
    readings:
      - rtitle: "Software Testing"
        rlink: "https://ocw.mit.edu/ans7870/6/6.005/s16/classes/03-testing/"
  - week: "6"
    date: "2"
    title: "CI/CD with GitHub Actions and Docker"
    link: "Activities/liascript-cicd.md"
    liapage: true
    deliverables:
      - dtitle: "Homework Assignment: Standup Reflection First Draft Due"
        dlink: "./Assignments/StandupReflection"
        points: 18
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
        rubricsection: first_draft
    readings:
      - rtitle: "Activity: Reproducible Environments with Docker"
        rlink: "Activities/liascript-containers.md"
        liapage: true
      - rtitle: "Continuous Integration by Martin Fowler"
        rlink: "https://martinfowler.com/articles/continuousIntegration.html"
  - week: "8"
    date: "0"
    title: "Code Coverage"
    link: "Activities/liascript-testingcodecoverage.md"
    liapage: true
    deliverables:
      - dtitle: "Objects/API Summary Report Due"
        dlink: "./Project/Design"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-design.md"    
  - week: "8"
    date: "1"
    title: "Control Flow Coverage"
    link: "Activities/liascript-testingcodecoverage.md"
    liapage: true
    deliverables:
      - dtitle: "Homework Assignment: Standup Reflection Due"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
      - dtitle: "Software Test Plan: Test Plan First Draft Due"
        dlink: "./Project/TestPlan"
        points: 21
        rubricpath: "_pages/Project/project-testplan.md"
        rubricsection: first_draft
  - week: "8"
    date: "2"
    title: "Code Quality"
    link: "./files/software-engineering/08-code-quality.pdf"
    readings:
      - rtitle: "Refactoring Guru (Courtesy of Eugene Thompson)"
        rlink: "https://refactoring.guru/"
  - week: "10"
    date: "0"
    title: "GUI"
    link: "Activities/liascript-gui.md"
    liapage: true
    deliverables:
      - dtitle: "Homework Assignment: Standup Reflection Due"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
      - dtitle: "Participation: First Self-Assessment Due"
        dlink: "./Assignments/Participation/SelfAssessment"
        points: 10
        submission_types: "written"      
        rubricpath: "_pages/Assignments/Participation/participation-selfassessment.md"
    readings:
      - rtitle: "User Interface Design Basics from usability.gov"
        rlink: "https://www.usability.gov/what-and-why/user-interface-design.html"
  - week: "10"
    date: "1"
    title: "Model-View-Controller (MVC)"
    link: "Activities/liascript-mvc.md"
    liapage: true
    readings:
      - rtitle: "MVC from MDN Web Docs"
        rlink: "https://developer.mozilla.org/en-US/docs/Glossary/MVC"
  - week: "10"
    date: "2"
    title: "Cloud Architectures"
    link: "Activities/liascript-cloud.md"
    liapage: true
    deliverables:
      - dtitle: "Software Test Plan: Test Plan Due"
        dlink: "./Project/TestPlan"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-testplan.md"
    readings:
      - rtitle: "Regli et al., A Reference Model for Agent-Based Systems"
        rlink: "https://tjkopena.com/publications/04926156.pdf"
  - week: "11"
    date: "0"
    title: "Cloud Architectures"
    deliverables:
      - dtitle: "Homework Assignment: Standup Reflection Due"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
    readings:
      - rtitle: "Activity: Publishing and Deployment"
        rlink: "Activities/liascript-deploy.md"
        liapage: true
      - rtitle: "Nguyen et al., An Agent Systems Reference Architecture"
        rlink: "https://apps.dtic.mil/dtic/tr/fulltext/u2/a549190.pdf"
  - week: "11"
    date: "1"
    title: "Secure Software Engineering"
    link: "Activities/liascript-softwaresecurity.md"
    liapage: true
    deliverables:
      - dtitle: "Homework Assignment: Securing Your Software Handed Out"
        dlink: "./Assignments/Security"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-security.md"
      - dtitle: "Participation: Security Knowledge Check Handed Out"
        dlink: "./Assignments/Participation/SecurityQuiz"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/Participation/participation-securityquiz.md"
      - dtitle: "Secure Code Review Assessment Handed Out"
        dlink: "./Assignments/SecurityCodeReview"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-securitycodereview.md"
      - dtitle: "Cybersecurity Capstone (Specialization) First Draft Handed Out"
        dlink: "./Assignments/SecurityCapstone"
        points: 18
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-securitycapstone.md"
        rubricsection: first_draft
    readings:
      - rtitle: "OWASP Top 10"
        rlink: "https://owasp.org/www-project-top-ten/"
      - rtitle: "Souppaya et al., NIST SP 800-218 (SSDF)"
        rlink: "https://csrc.nist.gov/pubs/sp/800/218/final"
  - week: "11"
    date: "2"
    title: "Ethical Case: The Therac-25"
    link: "Activities/liascript-ethicalcasetherac25.md"
    liapage: true
    readings:
      - rtitle: "Medical Devices: The Therac-25 by Nancy Levinson"
        rlink: "https://web.archive.org/web/20230315023228/https://www.cs.ucf.edu/~dcm/Teaching/COP4600-Fall2010/Literature/Therac25-Leveson.pdf"
      - rtitle: "Therac-25 Case Narrative"
        rlink: "https://onlineethics.org/cases/therac-25/therac-25-case-narrative"
      - rtitle: "THERAC-25: History's Worst Software Error by Kyle Hill"
        rlink: "https://www.youtube.com/watch?v=Ap0orGCiou8"
    deliverables:
      - dtitle: "Participation: Security Knowledge Check Due"
        dlink: "./Assignments/Participation/SecurityQuiz"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/Participation/participation-securityquiz.md"
  - week: "12"
    date: "0"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Homework Assignment: Standup Reflection Due"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
  - week: "12"
    date: "1"
    title: "Project Workshop"
    deliverables:
      - dtitle: "User Manual and Technical Documentation First Draft Handed Out"
        dlink: "./Project/DocumentationFinalReport"
        points: 18
        submission_types: "written"
        rubricpath: "_pages/Project/project-documentationfinalreport.md"
        rubricsection: first_draft
      - dtitle: "Homework Assignment: Securing Your Software First Draft Due"
        dlink: "./Assignments/Security"
        points: 18
        rubricpath: "_pages/Assignments/assignment-security.md"
        rubricsection: first_draft
      - dtitle: "Secure Code Review Assessment Due"
        dlink: "./Assignments/SecurityCodeReview"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-securitycodereview.md"
  - week: "12"
    date: "2"
    title: "Project Workshop"
  - week: "13"
    date: "0"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Homework Assignment: Standup Reflection Due"
        dlink: "./Assignments/StandupReflection"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-standupreflection.md"
      - dtitle: "Final Presentation: Code and Presentation Handed Out"
        dlink: "./Project/Presentation"
        points: 100
        rubricpath: "_pages/Project/project-presentation.md"
  - week: "13"
    date: "2"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Participation: Second Self-Assessment Handed Out"
        dlink: "./Assignments/Participation/SelfAssessment"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/Participation/participation-selfassessment.md"
      - dtitle: "Cybersecurity Capstone (Specialization) First Draft Due"
        dlink: "./Assignments/SecurityCapstone"
        points: 18
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-securitycapstone.md"
        rubricsection: first_draft
      - dtitle: "Cybersecurity Capstone (Specialization) Final Draft Handed Out"
        dlink: "./Assignments/SecurityCapstone"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-securitycapstone.md"
      - dtitle: "User Manual and Technical Documentation Final Draft Handed Out"
        dlink: "./Project/DocumentationFinalReport"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-documentationfinalreport.md"
      - dtitle: "Homework Assignment: Securing Your Software Due"
        dlink: "./Assignments/Security"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-security.md"
  - week: "14"
    date: "0"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Peer Review: Peer Review Survey Handed Out"
        dlink: "./Assignments/PeerReview"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-peerreview.md"
      - dtitle: "User Manual and Technical Documentation First Draft Due"
        dlink: "./Project/DocumentationFinalReport"
        points: 18
        submission_types: "written"
        rubricpath: "_pages/Project/project-documentationfinalreport.md"
        rubricsection: first_draft
  - week: "14"
    date: "1"
    title: "Project Workshop"
  - week: "14"
    date: "2"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Cybersecurity Capstone (Specialization) Due"
        dlink: "./Assignments/SecurityCapstone"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Assignments/assignment-securitycapstone.md"
      - dtitle: "Peer Review: Peer Review Survey Due"
        dlink: "./Assignments/PeerReview"
        points: 10
        submission_types: "written"
            
        rubricpath: "_pages/Assignments/assignment-peerreview.md"
  - week: "15"
    date: "0"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Participation: Second Self-Assessment Due"
        dlink: "./Assignments/Participation/SelfAssessment"
        points: 10
        submission_types: "written"
        rubricpath: "_pages/Assignments/Participation/participation-selfassessment.md"
      - dtitle: "User Manual and Technical Documentation Due"
        dlink: "./Project/DocumentationFinalReport"
        points: 100
        submission_types: "written"
        rubricpath: "_pages/Project/project-documentationfinalreport.md"
  - week: "15"
    date: "1"
    title: "Project Workshop"
    deliverables:
      - dtitle: "Final Presentation: Code and Presentation Due"
        dlink: "./Project/Presentation"
        points: 100
        rubricpath: "_pages/Project/project-presentation.md"
university:
  semester: "Spring"
  academicyear: "2024-25"
  fall:
  - kname: "Add Deadline"
    kdate: "2024/09/06"
    kdisplay: true
  - kname: "Mid Semester Grades Posted"
    kdate: "2024/10/11"
    kdisplay: false
  - kname: "Drop with a W Deadline"
    kdate: "2024/11/19"
    kdisplay: true      
  - kname: "Reading Day"
    kdate: "2024/12/10"
    kdisplay: true
  - kname: "Finals Week Begins"
    kdate: "2024/12/11"
    kdisplay: false
  - kname: "Finals Week Ends"
    kdate: "2024/12/17"
    kdisplay: false
  spring:
  - kname: "Add Deadline"
    kdate: "2025/02/04"
    kdisplay: true
  - kname: "Mid Semester Grades Posted"
    kdate: "2025/03/07"
    kdisplay: false
  - kname: "Drop with a W Deadline"
    kdate: "2025/04/18"
    kdisplay: true    
  - kname: "CoSA"
    kdate: "2025/04/23"
    kdisplay: true   
  - kname: "Reading Day"
    kdate: "2025/05/08"
    kdisplay: false
  - kname: "Finals Week Begins"
    kdate: "2025/05/09"
    kdisplay: false
  - kname: "Finals Week Ends"
    kdate: "2025/05/15"
    kdisplay: false    
  - kname: "Baccalaureate"
    kdate: "2025/05/16"
    kdisplay: false
  - kname: "Commencement"
    kdate: "2025/05/17"
    kdisplay: false    
  fallholidays:
  - date: "2024/10/14"
  - date: "2024/10/15"
  - date: "2024/10/16"
  - date: "2024/11/27"
  - date: "2024/11/28"
  - date: "2024/11/29" 
  springholidays:
  - date: "2025/01/20"  
  - date: "2025/01/21"
  - date: "2025/03/10"  
  - date: "2025/03/11"
  - date: "2025/03/12" 
  - date: "2025/03/13"
  - date: "2025/03/14"   
  
---

## Homework

### Assignments
A portion of the grade in the course will be earned by completing individual assignments. Be sure to start them early! Note that [collaboration and sharing rules](#collaboration) differ slightly for labs and assignments.

In addition, a significant portion of the course grade will take the form of a group project, including the design, planning, implementation, testing, documentation, and presentation of your project.  You will follow best practices in software engineering and design to accomplish these.  It is important that you adhere to these practices so that you remain organized and efficient as a software project team.  Part of your grade will evaluate not only your implementation but the extent to which you followed best practice and methodology in the process.

### Class Participation and Classroom Etiquette \[[^1]\]
For classroom attendance, the following rules apply:

- Please be attentive during class. There will be class exercises that involve coding, but class time should be used for learning computer science. It is imperative that technology be used for this purpose during our class time together. **Alternatively, please try to think of this as a safe space away from social media.** We could all use a break, and we are fortunate to have a good excuse to make that space.
- Please follow common courtesy. For instance, you can bring food and drink as long as it's not distracting, but please clean up after yourself if you do. Our janitorial staff deserves the utmost respect and help with their job.
- In-class exercises and "low stakes" activities will take place individually and in groups to assess our progress together.  These exercises will be given both synchronously (for example, in-class activities, pair programming exercises) and asynchronously (for example, pre-lab exercises, peer code reviews, book surveys) and will be graded on a participation basis.  These are given equal weight and form the basis of the class participation score.
- If a class session is remote, please feel free to make choices that make you most comfortable.  For example, I will record these sessions for students who cannot make the session or for those who would benefit from a review of the material.  I'd encourage you to enable your video feed if it is available, but if you need leave your video off, you feel free to do so; however, if you find that this becomes necessary on a prolonged basis, please see me to discuss.  Please keep your microphone on mute to avoid background noises while others are speaking; however, please do not feel "mic fright" about unmuting to speak up and participate anytime.  If, however, you would prefer to communicate via the chat interface (either exclusively or in combination with your audio/video), you should feel free to do that.  Whether in-person or remote, all I ask is that you engage as best you can; the material is challenging but fun, and we're all here to learn new things together.

[^1]: This introduction is adapted from Dr. Tralie's CS173 [Course Syllabus](http://www.ctralie.com/Teaching/CS173_S2020/index.html).
