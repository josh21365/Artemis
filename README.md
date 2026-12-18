# CS 305 – Artemis Financial Secure Software Project

## Project Overview

Artemis Financial was the client for this project. The company needed to improve the security of its software application to better protect sensitive financial information and maintain secure communications. The goal was to identify potential security vulnerabilities and implement secure coding practices to reduce risks. The project involved improving data integrity through SHA-256 hashing, securing communication using HTTPS, and evaluating dependencies for known vulnerabilities.

## Reflection

### 1. Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial was a financial services company that needed assistance improving the security of its software application. The main issue was making sure sensitive information was protected and that the application could securely communicate with clients. The company needed security improvements that would help protect data from unauthorized access or modification. My work focused on implementing secure communication, checksum verification, and reviewing the application's dependencies for potential vulnerabilities.

### 2. What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

I think I did well at identifying potential security risks and understanding how different security measures could help protect the application. I used OWASP Dependency-Check to scan the application's dependencies for known vulnerabilities and reviewed the code while making security improvements. I also implemented SHA-256 hashing and HTTPS to help protect data integrity and communication.

Coding securely is important because software vulnerabilities can expose sensitive information, allow unauthorized access, and create opportunities for attacks. Strong security practices help protect a company's information, reduce the risk of financial losses, maintain customer trust, and protect its reputation.

### 3. Which part of the vulnerability assessment was challenging or helpful to you?

One of the most challenging parts was using OWASP Dependency-Check and understanding the vulnerability reports. Some dependencies contained multiple reported vulnerabilities, and it was important to understand which findings were relevant and which required further investigation. Learning how to interpret these reports helped me better understand the importance of keeping software dependencies updated and evaluating third-party libraries instead of only focusing on my own code.

### 4. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased layers of security by implementing HTTPS to encrypt communication between the client and the application, SHA-256 hashing for checksum verification, and OWASP Dependency-Check to identify known vulnerabilities in the application's dependencies. Each measure addresses a different security concern, providing more protection than relying on a single security feature.

In future projects, I would continue using vulnerability scanning tools such as OWASP Dependency-Check, reviewing security reports, and following established security guidelines. I would also consider the severity of vulnerabilities, the potential impact on the application, and the appropriate mitigation before deciding how to address each issue.

### 5. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I tested the application after making changes to ensure that it continued to function correctly. I verified that the application could run without errors and that the SHA-256 checksum functionality worked as expected. I also configured HTTPS and confirmed that the application could be accessed through a secure connection. After refactoring, I ran OWASP Dependency-Check again to review the application's dependencies and identify any known vulnerabilities. These steps helped verify that the security improvements did not break the existing functionality.

### 6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Some of the most useful tools and resources I used were Java, Spring Boot, OWASP Dependency-Check, and Java Keytool for certificate generation. I also used SHA-256 for checksum verification and HTTPS for secure communication. Researching NIST recommendations helped me understand encryption standards, including AES-256-GCM, and the importance of secure key management. In future projects, I can apply these tools and practices to identify vulnerabilities, protect sensitive information, and develop more secure applications.

### 7. Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

I would show future employers my completed Practices for Secure Software Report because it demonstrates my ability to evaluate software security and apply secure coding practices. It includes my recommendations for AES-256-GCM encryption, SHA-256 checksum verification, HTTPS configuration, and dependency vulnerability scanning. I could also demonstrate the application running with HTTPS enabled, explain how I generated and configured security certificates, and show the OWASP Dependency-Check report. This project demonstrates my understanding of software security, vulnerability assessment, testing, and secure application development.

---

## Skills and Technologies Demonstrated

- Java and Spring Boot
- Secure software development
- SHA-256 hashing and checksum verification
- AES-256-GCM encryption concepts
- HTTPS and SSL/TLS certificates
- Java Keytool
- OWASP Dependency-Check
- Vulnerability assessment and mitigation
- Secure coding practices
- Software testing and code refactoring
