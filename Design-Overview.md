# Poster
![](https://github.com/Kr1sHao/GameScience/blob/main/Poster/GameScience-SPEECHEASY-Poster.jpg)

# Prototype
### Overview
**SpeechEasy** is a software and hardware solution designed to help international students alleviate speech anxiety during presentations. The system consists of two components:

1. **Web-based Prompter**: A user-friendly web interface where students can upload their speech scripts. During the presentation, the prompter displays the script and provides real-time visual encouragement when the audience interacts with the system.

2. **Arduino-based Hardware**: The physical component of the system involves buttons placed on desks in the classroom. When students press these buttons, a servo-driven encouragement device is activated. Simultaneously, the speaker receives supportive messages and icons in their web-based prompter.

### Components

#### Arduino Hardware:
- The Arduino script monitors button presses and controls the servo motor to give visual encouragement.
- The servo moves incrementally with each button press, giving the speaker the impression of rising encouragement.
- Once all buttons are pressed, a "reset" occurs, readying the system for the next session.

#### Web Prompter:
- The web application displays the script during presentations.
- Encouragement messages and icons are sent to the screen based on input from the Arduino setup.

### Requirements

#### Hardware:
- Arduino Uno or similar microcontroller
- Servo motor
- Push buttons
- Resistors (for the buttons)

#### Software:
- Arduino IDE (for uploading the code to the microcontroller)
- Web browser (for using the prompter interface)

### Installation

#### 1. Hardware Setup:
- Connect the buttons to the Arduino as described in the `Arduino_Codebase.ino` file.
- Attach the servo motor to pin 9 of the Arduino.
- Upload the code to the Arduino using the Arduino IDE.

#### 2. Web Application:
- The web application consists of an `index.html`, `styles.css`, and `script.js` file located in the `Scripter` folder.
- Open the `index.html` file in a web browser to use the prompter interface.

### How It Works

#### 1. Hardware (Arduino):
- When any button is pressed, the servo rotates 30 degrees, and a message is sent via serial communication to the web application.
- After three button presses, the system resets for the next use.

#### 2. Web Application:
- The prompter displays real-time feedback as the speaker gives their presentation.
- Upon receiving serial communication from the Arduino hardware, supportive messages are displayed on the prompter to boost the speaker’s confidence.

### File Structure
- **Arduino_Codebase.ino**: Arduino code responsible for reading button presses and controlling the servo motor.
- **Scripter Folder**:
  - `.vscode`: Settings for the development environment.
  - `image`: Contains any images/icons used for encouragement.
  - `index.html`: The main HTML file for the web-based prompter.
  - `script.js`: JavaScript file that handles the communication between the Arduino and the prompter.
  - `styles.css`: Styling for the prompter interface.

For more information on the prototype implementation code, please visit: [Prototype Codebase](https://github.com/Kr1sHao/GameScience/tree/main/Codebase)
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/Final%20Prototype.jpg)

# Summary
In our team project, we focused on addressing the problem space of ‘social anxiety in classroom presentations for college students’. Social anxiety is a common challenge for many students in their daily lives on campus, especially when they have to stand up in front of a crowd and give a classroom presentation. Whether it's a group presentation or an individual speech, many students feel a tremendous amount of pressure from the attention of their peers and instructors, which can lead to typical symptoms of social anxiety, such as rapid heart rate, confused thinking, and speech impediments. This anxiety not only affects students' academic performance, but also weakens their self-confidence and future communication skills in the workplace.

To help students cope with this dilemma effectively, we have designed a solution called ‘SpeakEasy’. The solution consists of two main components: a teleprompter web page and an instant encouragement device. The teleprompter web page allows speakers to view their speech while they are speaking and provides encouragement and support through a linkage function with the encouragement device. The encouragement device consists of a number of buttons and a helm, which allows the audience to convey encouragement by pressing the buttons, and the helm rotates in response to the button presses, ultimately displaying a model of encouragement to help the speaker alleviate their anxiety in the moment. This design aims to provide immediate support, allowing speakers to receive positive feedback from the audience in stressful situations, which in turn boosts their self-confidence and performance.

Through this project, we hope to effectively alleviate students' anxiety during presentations and enable them to express themselves more confidently in the classroom.

# Design Progress
After the team was formed in the sixth week, we chose a topic we were all interested in - ‘Social anxiety faced by college students in their daily campus life’ as the research direction of the team project based on the problem areas recommended by the teaching team. In order to explore this issue more deeply, we plan to understand the needs of our target users through both questionnaires and interviews. In the process, we collected 21 questionnaires and conducted in-depth interviews with 6 university students(More user research information details please transfer to appendix). 

Through in-depth analyses of these data, we found that college students commonly experience social anxiety in the campus environment, especially in specific scenarios, such as public speaking, group discussions, and face-to-face social interactions. The majority of respondents indicated that when speaking in class, they tended to worry about expressing themselves inappropriately or were afraid of being criticised, thus further exacerbating their anxiety. For example, some students mentioned that they were often afraid to actively participate in group discussions for fear of saying the wrong thing or being rejected by their peers.

Further analyses showed that the main triggers of social anxiety included worries about one's own performance, fear of being misunderstood, and hypersensitivity to others' evaluations. Anxiety was particularly acute when students interacted with new peers or faced cultural differences. Many students feel stressed when they worry that their performance in public or in team activities will not meet the expectations of others. For example, during presentations, some students feel anxious because of poor language fluency or fear of making mistakes. In the face of these anxieties, most students use coping strategies such as deep breathing, interacting with familiar friends, or reducing their social activities; however, these methods only provide short-term relief and do not address the root cause of the problem.

After analysing the data, our team further discussed and decided to focus the problem space on ‘how to help college students alleviate social anxiety during classroom presentations’. This decision was based on feedback from user research, which showed that classroom presentations were the most common scenario in which college students felt socially anxious. In addition, we built a clear Persona based on the insights from the user study to help us better understand the needs and pain points of our target users, which provided strong support for the subsequent design decisions.
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/Persona.png)

Once we identified the specific problem, our team engaged in brainstorming sessions to explore potential solutions. 
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/Prototype%20Ideation%20Brainstorming.jpg)
After discussions, we envisioned a project prototype that combines the concepts of social and mobile applications. The prototype is a mobile application with a teleprompter webpage with multiplayer online and encouragement features. When a user is giving a classroom presentation, students or friends offstage can send encouraging words and emoticons through the app to help ease the speaker's anxiety in the moment. Finally, We completed the low-fidelity and high-fidelity designs for the first version of the prototype prior to the Week 8 stand-up meeting.
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/Low%20Fidelity/Lowfi%20Overview.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/High%20Fidelity/Highfi%20Overview.jpg)

After completing the first version of the design, we invited the users who participated in the initial research to conduct user testing of our Figma prototype. Most of the users gave feedback that typing and sending encouraging messages during a speech tends to distract the audience, and even makes the speaker mistakenly think that he/she is not performing well, which in turn increases anxiety. In addition, some users pointed out that when the speaker is on stage, most of his/her attention is focused on the content of the speech, and he/she is not able to read the encouragement messages.
![](https://github.com/Kr1sHao/GameScience/blob/main/Photos/User%20Testing/User%20Testing1.jpg)

Based on this feedback, we iterated on the prototype to optimise it. We replaced the original textual encouragement feature with a physical device, designing a device consisting of multiple buttons and a servo labelled with an encouragement emoticon. The users of the device are audience members sitting at the same table, and only the collaboration of these audience members can make the encouragement device work effectively. When the audience wants to provide encouragement to the speaker, they can press their respective buttons. For each button pressed, the servo rotates at a certain angle until, after everyone has pressed their buttons, the servo displays an encouragement model that conveys support and encouragement to the speaker. This design avoids the problem of audience typing distraction.

In addition, we retained the design of the teleprompter page and added a linkage effect with the physical encouragement device: when a button in the encouragement device is pressed, the speaker's teleprompter interface will synchronously display an encouraging emoticon and preset words of encouragement.

With a clear iterative direction, we crafted and mapped out detailed storyboards to clearly define the core functionality and user experience path of the prototype. Based on these design plans, we smoothly pushed forward the development work and finally successfully completed the construction of the functional prototype.
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/Storyboard.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Prototyping%20Process%20Builds/Final%20Prototype.jpg)

# Contribution
Wang Liao: User Research, Prototype Development, Poster Design, User Testing, Prototype Ideation<br/>
Kris Yang: Prototype Develoment, Poster Design, Persona, User Testing, Prototype Ideation，Prototype Design<br/>
Xulong Wen: Literature review, User Research, Storyboard, Prototype Ideation, Ethical Analysis<br/>
Haoxin Fan: Literature review, User Research, Prototype Ideation

# Appendix
## Questionnarie Data
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question1.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question2.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question3.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question4.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question5.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question6.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question7.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question8.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question9.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question10.png)
![](https://github.com/Kr1sHao/GameScience/blob/main/Questionnaire%20Data/Questionnaire%20Question11.png)
## Interview Transcript
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript1_Page_1.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript1_Page_2.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript2_Page_1.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript2_Page_2.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript3_Page_1.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript3_Page_2.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript4_Page_1.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript4_Page_2.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript5_Page_1.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript5_Page_2.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript5_Page_3.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript6_Page_1.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript6_Page_2.jpg)
![](https://github.com/Kr1sHao/GameScience/blob/main/Interview%20Transcript/Interview%20Transcript6_Page_3.jpg)