[Access to the document](https://docs.google.com/document/d/1ws3opIMPCMRHkkkMSZi1E6JWiUhky_OVpATpFw8nRNQ/edit)

# Deliverable 1: Project definition and Software Requirements Specification
![image](https://github.com/Jarodriguo/EmpathEase/assets/69641329/0ac3ecb2-93ea-4e19-bdb1-178781d7f652)
# 1. Introduction
## 1.1. Purpose
The purpose of the software is to bring personalized emotional support, our idea is to create a resource that allows you to communicate with a ChatBot instead of talking with someone else about your feelings, thoughts, ideas, etc. Making use of artificial intelligence powered by OpenAI 
## 1.2. Scope
* The software we are developing is called EmpathEase

* The software we are going to work on, will provide to the user a constant communication, a customizable interface that allows to maintain a connection between the user and the ChatBot. The principal idea is to give the user a safe communication and make him/her finally feel better.

* EmpathEase upgraded the communication and the user experience by bringing a safe and reliable platform, also, for people that prefer virtual communication without direct contact, avoid the consequences of face to face communication and allow users to communicate at their own pace and in their own way. The objectives of this software are, first of all, guarantee ease of use and the user’s data security. The goals of this software are to provide a high-quality communication tool for users and to help them feel better through safe and effective communication. Then, the goals are, make the software recognizable and accessible for everyone.

* The first requirement is based on the suggestion of daily or weekly routines depending on the kind of problem the user has. Then the login system and account manage where the user can change the account or delete the ChatBot that was already created. And finally, the implementation of a journal that lets the user see their previous entries to help them analyze their improvement
## 1.3. Product Overview   
### 1.3.1. Product perspective
* System interfaces:  Since EmpathEase is not linked to any larger health network, it may not have any system interfaces with other related products. However, it could still have system interfaces with other systems or platforms that could enhance its functionality. For example, you could have a system interface with a user account management system to allow users to create and manage their accounts.

* User interfaces: The user interface for EmpathEase could be a chat interface where the user can communicate with the chatbot through text messages. The interface could be designed to be user-friendly and intuitive, allowing the user to easily express their thoughts and feelings to the chatbot.

* Hardware interfaces: The hardware interfaces for EmpathEase could include devices such as computers, smartphones, and tablets that allow the user to access the chatbot through a web browser or mobile. The hardware requirements for these devices would need to be considered to ensure that the chatbot can operate smoothly and efficiently.

* Software interfaces: The software interfaces for EmpathEase could include integration with other software systems or platforms that could enhance the user experience. For example, EmpathEase could integrate with a natural language processing library to improve its ability to understand and generate responses in different languages. It could also integrate with a machine learning library to improve its ability to analyze the user's writing patterns and determine their emotional state.

* Communications interfaces: The communications interfaces for EmpathEase could include an internet connection required to access the chatbot and transfer data between the chatbot and integrated platforms. The chatbot could also use secure communication protocols to ensure that user data is transmitted safely.

* Memory: EmpathEase would need to operate within the memory constraints of the user's device, as well as within any memory constraints imposed by integrated platforms. The chatbot could use efficient data storage and retrieval techniques to minimize its memory footprint.

* Operations: The operations of EmpathEase could include analyzing the user's writing patterns to determine their emotional state, generating personalized responses based on this analysis, and exchanging data with integrated platforms or libraries to provide a more complete user experience. The chatbot could use artificial intelligence techniques such as natural language processing and machine learning to improve its ability to understand and respond to the user's needs.

* Site adaptation requirements: The site adaptation requirements for EmpathEase could include the ability of the chatbot to adapt to different languages and cultures. This could involve using natural language processing techniques to understand and generate responses in different languages, as well as incorporating cultural knowledge into the chatbot's responses.
### 1.3.2. Product functions
Talking about capabilities the principal ones are, the fluid communication between the user and EmpathEase, giving proper answers according to what the user is talking about, also, saves you time and waiting, introducing the short waiting time for each response. Another capability is that the ChatBot is always connected to internet
### 1.3.3. User characteristics
* The intended users of EmpathEase , the web-based psychological assistance chatbot, are individuals seeking emotional support. These users may have varying levels of education and technical expertise, and may come from diverse backgrounds and cultures.

* EmpathEase is designed to be accessible and easy to use for all users, regardless of their level of technical expertise. The user interface is intuitive and user-friendly, allowing users to communicate with the chatbot through text messages.

* Accommodations have been made for users with disabilities, such as the use of alternative input methods. For example users with motor impairments can use voice recognition or other alternative input methods.

* Overall, EmpathEase aims to provide personalized emotional support to a wide range of users, taking into account their individual characteristics and needs.
### 1.3.4. Limitations
* Regulatory policies: EmpathEase will need to adhere to various data protection and privacy regulations, such as the General Data Protection Regulation (GDPR), depending on the nature of the user data it handles. These regulations impose strict requirements on how personal and sensitive data is collected, stored, processed, and shared. Failing to comply with these regulations could result in legal consequences, fines, and damage to the app's reputation.

* Hardware limitations (e.g., signal timing requirements): The performance of EmpathEase's AI chatbot heavily relies on the capabilities of the user's device. While modern smartphones and computers can handle complex AI processing, older or less powerful devices might struggle with the computational demands of natural language processing. Ensuring that the app remains responsive and functional across a wide range of devices can be a challenge.

* Interfaces to other applications: EmpathEase might offer integration with other apps to enhance user experience, but doing so exposes the app to potential security vulnerabilities. Poorly secured APIs or data exchanges could lead to data leaks, unauthorized access, and breaches. Thorough security assessments and ongoing monitoring of integration points are essential to maintain user data integrity.

* Parallel operation: During peak usage times, a large number of users might simultaneously interact with EmpathEase. This heavy load could strain the app's server resources, causing slow response times or even server crashes. Implementing efficient load balancing and resource allocation strategies are critical to maintaining consistent performance under varying user loads.

* Audit functions: EmpathEase's audit functions would involve keeping records of user interactions and conversations. While this is essential for accountability and improving the AI's responses, storing vast amounts of data could lead to increased storage costs and potential privacy concerns if user data is not adequately protected.

* Control functions:  Developing an AI that consistently understands and provides empathetic responses to a wide range of user emotions and contexts is challenging. The AI may misinterpret user input, leading to responses that are off-topic or insensitive. Ensuring the AI's responses align with the app's intended purpose requires continuous training and refinement.

* Signal handshake protocols (e.g., XON-XOFF, ACK-NACK): The signal handshake protocol is crucial for secure communication between user devices and the app's servers. If this protocol is not well-designed and properly implemented, it could become a target for malicious attacks. Ensuring strong encryption, authentication, and authorization mechanisms is essential to prevent unauthorized access or data interception.

* Quality requirements (e.g., reliability): Consistently delivering high-quality responses that effectively address users' emotional states and problems is a difficult challenge. The AI may struggle to understand context, leading to generic or inaccurate advice. Balancing automation with the need for human intervention to handle complex or sensitive cases is essential for maintaining user satisfaction.

* Criticality of the application: EmpathEase provides emotional support, but it's important to avoid creating a sole dependency on the app for users facing serious mental health issues. The app should clearly communicate its limitations and encourage users to seek professional help when necessary. Failing to do so could result in inadequate care and negative outcomes.

* Safety and security considerations: Striking a balance between providing open communication and protecting users from harmful or triggering content is challenging. Over-filtering could hinder genuine conversations, while under-filtering could expose users to inappropriate or harmful material. Implementing effective content moderation mechanisms is essential to maintain a safe and supportive environment.

* Physical/mental considerations: EmpathEase's AI might struggle to accurately assess the severity of a user's mental health condition, potentially leading to inaccurate advice or recommendations. Relying solely on automated responses in critical situations could result in inappropriate guidance, emphasizing the importance of human intervention and facilitating connections to mental health professionals.
## 1.4. Definitions
* AI: Artificial Intelligence. Refers to the simulation of human intelligence in machines that are programmed to think and learn like humans.
* Chatbot: A computer program designed to simulate conversation with human users, typically through text-based interactions. It uses AI techniques to understand and respond to user inputs.
* SRS: Software Requirements Specification. A document that describes the intended behavior of a software system from a user's perspective. It includes functional and non-functional requirements, constraints, and interfaces.
# 2. References
* Sample input/output formats, descriptions of cost analysis studies, or results of user surveys: 
The following examples illustrate the interaction between users and the AI chatbot:

Input: "I'm feeling really down today."
Output: "I'm here to listen. Can you tell me more about what's bothering you?"

Input: "I've been struggling with anxiety."
Output: "I'm here to support you. Let's dive deep into what you are feeling."

A comprehensive cost analysis study was conducted to estimate the financial aspects of developing and maintaining the EmpathEase app. The study includes projections for development costs, server hosting expenses, and ongoing support and updates. Since this app is purely an university project, we’re not going to spend money on advertising or hosting our servers; that means the app is going to be using entirely free services to satisfy our needs.  

* A description of the problems to be solved by the software:  EmpathEase addresses the limitations of traditional mental health support systems by offering a responsive and personalized AI chatbot that can provide immediate emotional support to users. The app aims to bridge the gap between individuals seeking support and the availability of timely assistance.
# 3. Specific requirements
## 3.1. External interfaces
* Name of item: Chat Interface

* Description of purpose: Allows users to communicate with the chatbot through text messages.

* Source of input or destination of output: Users input text messages, and the chatbot generates responses.

* Valid range, accuracy, and/or tolerance: Accepts a wide range of text inputs from users.

* Units of measure: N/A

* Timing: Real-time interaction with the chatbot.

* Relationships to other inputs/outputs: Interacts with the chatbot to exchange messages.

* Screen formats/organization: The chat interface should be organized and visually appealing.

* Window formats/organization: The chat interface should be displayed in a user-friendly window.

* Data formats: Text messages in a standardized format.

* Command formats: Text commands entered by the user.

* End messages: Messages indicating the end of a conversation or session.
## 3.2. Functions
* If the user wants to personalize the aspect of the ChatBot, the system should allow to do it

* Depending the way the user types, the ChatBot should respond accordingly the emotion you have

* The communication between the ChatBot and the user shall be encrypted to ensure safety and privacy be completely safe, avoiding sharing with third parties

* The information between the user and the Chatbot shall be AI-Powered and filtered be completely safe, be constant, no long response times 

* If the user wants to change the language of the ChatBot, the system should allow to do it

* If the user wants to get help on how to use the ChatBot, the system should provide help information

* If the user wants to report a bug or give feedback on the ChatBot, the system should provide a way to do it.

* A login system and a Account Management where the user can find thing like if they want to delete their account on the ChatBot

* The ChatBot would also suggest diary or weekly routines depending of the kind of problem the user has

* A journal that lets the user see their previous entries to help them analyze their improvement

* A page where their can find examples of people and daily quotes or motivational speeches

* The user could allow a notification system that reminds them to share their feelings to improve the chances of progressing

* The app includes a crisis response feature that lets the user press whenever they're feeling severe anxiety, distress and other emotions, it automatically sends a text message or calls the number chosen by the user or emergency lines, notifying them the status of the user.

* The user can see their progress reflected in a virtual pet or symbolization that stays healthy if the user uses the app.

* The app incorporates gamified elements to encourage user engagement, such as earning rewards for consistent usage.

* The app can connect to wearable devices that are compatible with reading certain types of data and displays them in the app.

* When the user first installs the app, a tutorial pops up to teach him or her how to use the apps and to get familiar with its functionalities. 

* The app generates periodic progress reports summarizing the user's emotional state and growth.

* Users can join virtual support groups to connect with others facing similar emotional challenges, they have the option to maintain their identity private.

* Users can export their conversation history and emotional progress data for personal records or sharing with mental health professionals.

## 3.3. Usability requirements
* The interface of the web page will be intuitive, which will facilitate its use and also it will make it more understandable

* The software shall respond quickly to the questions or the information that the user will provide

* The software shall have mechanisms to prevent errors, providing clear information about the error to let the user know what it is.

* The software will have a customizable interface in the sense that the user will be able to modify the color, text font and layout of the chatbot

* The system shall maintain consistency in terms of design, presentation and terminology
## 3.4. Performance requirements
* Response time: The system should respond to user actions within 2 seconds to ensure a smooth and efficient user experience. 

* Throughput: The system should be able to handle a minimum of 100 concurrent user sessions without significant degradation in performance. 

* Scalability: The system should be able to scale up to accommodate an increasing number of users and data without compromising performance. It should be able to handle at least 1000 users simultaneously. 

* Reliability: The system should have a minimum uptime of 99.9% to ensure that it is available to users whenever they need it. 

* Resource utilization: The system should optimize the use of system resources such as memory and processing power to ensure efficient performance and minimize resource wastage.
## 3.5. Logical database requirements
* Types of information used by various functions: The types of information used by various functions in EmpathEase may include user profiles, emotional states, user interactions, conversation history, and user preferences.

* Frequency of use: The frequency of use for the information in the database will vary depending on the specific function. For example, user profiles may be accessed frequently for personalization purposes, while conversation history may be accessed less frequently for analysis or training purposes.

* Accessing capabilities: The database should provide efficient and secure access capabilities to ensure that authorized users can retrieve and modify the necessary information. This may include user authentication, role-based access control, and appropriate query optimization techniques.

* Data entities and their relationships: The data entities in the EmpathEase database may include users, conversations, emotional states, messages, and preferences. These entities will have relationships such as one-to-one (e.g., user to profile), one-to-many (e.g., user to conversations), and many-to-many (e.g., conversations to messages).

* Integrity constraints: The database should enforce integrity constraints to ensure the accuracy and consistency of the stored data. This may include constraints such as unique identifiers, referential integrity, data validation rules, and data type constraints.

* Data retention requirements: The database should have data retention requirements to determine how long certain types of data should be stored. This may be influenced by legal or regulatory requirements, as well as business needs. For example, conversation history may need to be retained for a certain period for analysis or compliance purposes.
## 3.6. Design constraints
* Compatibility with different web browsers: The system should be designed to be compatible with popular web browsers such as Chrome, Firefox, Safari, and Edge. This ensures that users can access and use EmpathEase regardless of their preferred browser. 

* Responsive design: The system should be designed to be responsive, adapting to different screen sizes and resolutions. This ensures that users can have a consistent and optimal experience whether they are accessing EmpathEase from a desktop computer, laptop, tablet, or mobile device.

* Security requirements: The system should adhere to industry best practices for security to protect user data and ensure privacy. This includes implementing secure authentication mechanisms, encrypting sensitive data, and regularly updating and patching any vulnerabilities. Compliance with relevant data protection and privacy regulations should also be considered. 

* Performance considerations: The system should be designed to handle a large number of concurrent users and provide a responsive and smooth user experience. This may involve optimizing database queries, caching frequently accessed data, and implementing efficient algorithms for processing user inputs. 

* Integration with external systems: If EmpathEase needs to integrate with external systems or APIs, the design should consider the compatibility and security aspects of these integrations. Thorough security assessments and ongoing monitoring should be conducted to ensure the integrity and confidentiality of data exchanged between EmpathEase and external systems. 

* Scalability: The system should be designed to be scalable, allowing for future growth and increased user demand. This may involve using scalable infrastructure and cloud-based services that can handle additional users and data without compromising performance. 

* User experience: The design should prioritize a user-friendly and intuitive interface, making it easy for users to navigate, interact with the system, and access the desired features. Usability testing and user feedback should be considered during the design process to ensure a positive user experience.
# 4. Video
The video in Google Drive:

[Video](https://drive.google.com/file/d/1SMwEek9-nGjPqOKyPWCnHvw391Pa0y4J/view?usp=drivesdk)
# 5. Project management
The project in GitHub:

[GitHub](https://github.com/Jarodriguo/EmpathEase/wiki/Homework)