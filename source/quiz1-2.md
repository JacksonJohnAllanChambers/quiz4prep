Here is the coherent extraction of the text from the provided images, organized by quiz, followed by the grading summary.

---

### **Student Information**
*   **Course:** Computer Engineering Fundamentals [ECED3410]
*   **Student Name:** Alice Balser
*   **Dal ID:** B00954620

---

### **Quiz 1 [Oct 10, 2025]**
**Maximum Time:** 25 minutes
**Maximum Points:** 20

**Scenario Context:**
Your engineering team is developing a smart AI-assisted traffic control and monitoring platform for Halifax Regional Municipality. The system uses IoT sensors embedded at intersections, a central control application that analyzes data in real time, and a mobile dashboard for administrators and emergency responders. During the initial stage of the project when you are in the process of selecting an SDLC technique to be followed by the process of requirement engineering, answer the following questions.

#### **Section 1: SDLC – Waterfall and Agile**

**Q1.** This project involves several hardware-dependent modules that need extensive testing on physical prototypes. The client (HRM) wants to lock down requirements before development starts. Which SDLC model would be most appropriate?
*   A. Agile Scrum
*   B. Spiral
*   **C. Waterfall [Student Selected]**
*   D. Extreme Programming

**Q2.** State Yes or No for each statement about this project:
*   a. The Agile approach is suitable when the client expects evolving requirements. **[Student Answer: Yes]**
*   b. The Waterfall model allows overlapping between design and implementation. **[Student Answer: No]**
*   c. Hardware integration testing can be delayed until the end in Agile. **[Student Answer: No]**

**Q3.** Identify which of the two project tracking representations is most appropriate for Scrum and Kanban should this project transition to an Agile approach.?
*   **Left Image (Line graph decreasing over time):** Labeled by student as **"Scrum"**
*   **Right Image (Columns: Backlog, To Do, In Progress, Done):** Labeled by student as **"Kanban"**

#### **Section 2: Problem Refinement, Requirement Gathering, and Elicitation**

**Q4.** During problem refinement, the software engineering team realizes that this new traffic system must collect data every second, but processing can occur every 30 seconds. This detail primarily belongs to which requirement type?
*   **A. Functional Requirement [Student Selected]**
*   B. Non-functional Requirement
*   C. System Limitation
*   D. Assumption
*   *(Grading Note: Marked with "-2")*

**Q5.** Using the MoSCoW method, which of the following should be labeled as a Must Have for this project?
*   A. AI-based congestion prediction
*   **B. Manual override of signals by emergency services [Student Selected]**
*   C. Night-time visualization mode for dashboard
*   D. Historical trend analysis of traffic data

**Q6.** Match each feature of this project to its Kano category by connecting the relevant items in the following two lists.
*   1\. Signal timing adjustment works automatically — connects to — **b. Basic Need**
*   2\. Predictive analytics for next-hour congestion — connects to — **c. Excitement Need**
*   3\. Dashboard loads within 5 seconds — connects to — **a. Performance Need**
*   *(Grading Note: Marked with "-1")*

**Q7.** The project team organizes stakeholder workshops, conducts city engineer interviews, and performs site visits to understand user pain points. These activities represent which of the following SDLC process?
*   A. System Testing
*   **B. Requirement Elicitation [Student Selected]**
*   C. System Design
*   D. Maintenance Phase

#### **Section 3: Scenario-Based Modeling and Data Flow Diagrams (DFD)**

**Q8.** Draw a use-case diagram with UML notations. This diagram should show the interaction of a vehicle and a pedestrian with system objects (duration and light color) with a light on as the output.
*   **Student Drawing:** A box representing the system contains bubbles labeled "Red for x mins", "Green for x mins", and "Yellow for x mins".
    *   Actor "Vehicle" (stick figure/car icon) connects to "Red", "Green", and "Yellow".
    *   Actor "Pedestrian" (stick figure) connects to "Red".
    *   Text on side: "Red On", "Green On", "Yellow On".
*   *(Grading Note: Marked with "?" and "0")*

**Q9.** In the context (Level 0) DFD for this project, which of the following correctly matches DFD components with system elements?
*   **A. "IoT Sensor" $\rightarrow$ External Entity [Student Selected]**
*   B. "Traffic Database" $\rightarrow$ Process
*   C. "Signal Controller" $\rightarrow$ Data Store
*   D. "Monitor Traffic Flow" $\rightarrow$ External Entity

**Q10.** Draw a Level 1 DFD for this traffic system, showing the following components with the direction of data flow among these elements:
*   Processes: Collect Sensor Data, Analyze Traffic Patterns, Control Signal Timings
*   External Entities: IoT Sensors, Administrator, Emergency Services
*   Data Stores: Traffic Database
*   **Student Drawing:**
    *   **IoT Sensors** $\rightarrow$ **Process: Collect Sensor data** $\rightarrow$ **Data Store: Traffic DB**
    *   **Administrator** $\rightarrow$ connects to **Data Store: Traffic DB** and **Process: Control signal timings**
    *   **Traffic DB** $\rightarrow$ **Process: Analyze Traffic patterns** $\rightarrow$ **Process: Control signal timings**
    *   **Emergency Services** $\rightarrow$ **Process: Control signal timings**
*   *(Grading Note: Marked with "-1")*

---

### **Quiz 2 [Oct 24, 2025]**
**Maximum Time:** 20 minutes
**Maximum Points:** 20

**Scenario Update:**
Carrying forward the scenario from the previous quiz, where this was stated that your engineering team is developing a smart AI-assisted traffic control and monitoring platform for the Halifax Regional Municipality (HRM). The system uses IoT sensors embedded at intersections, a central control application that analyzes data in real time, and a mobile dashboard for administrators and emergency responders.

During the initial stage of the project, your team performed SDLC selection and requirement engineering, identifying critical performance, safety, and scalability requirements. This quiz focuses on the next phase, when the project has now entered the system design phase, where modeling, architecture selection, and technology stack decisions are being made.

#### **Section 1: Behavioral and Class Modeling**

**Q1.** During system design, a UML sequence diagram is created to show how an "Emergency Vehicle" interacts with "Signal Controller" and "Central Server" objects to clear intersections in real time. What type of model is this?
*   A. Structural Model
*   **B. Behavioral Model [Student Selected]**
*   C. Class Model
*   D. Deployment Model

**Q2.** Draw a simple UML State Diagram to represent the behavior of a traffic light system that cycles between Green, Yellow, and Red states based on timer events. Label each state clearly and indicate the transitions with arrows and event triggers.
*   **Student Drawing:**
    *   Start node $\rightarrow$ **[Green]** $\rightarrow$ labeled "$t \ge tg$" $\rightarrow$ **[Yellow]** $\rightarrow$ labeled "$t \ge ty$" $\rightarrow$ **[Red]**
    *   **[Red]** loops back to **[Green]** labeled "$t \ge tr$".
    *   **Legend:** $t$ = time elapsed at state, $tg$ = time green, $ty$ = time yellow, $tr$ = time red.

**Q3.** The class `TrafficSensor` includes attributes like `sensorID`, `location`, and `dataRate`, and methods like `collectData()` and `transmitData()`. This description corresponds to which type of UML model?
*   **A. Class Model [Student Selected]**
*   B. Sequence Model
*   C. Behavioral Model
*   D. Entity-Relationship Diagram

**Q4.** Draw a simple UML class diagram to represent the following class: TrafficSensor (attributes: sensorID, location; methods: collectData())
*   **Student Drawing:** A standard UML class box with three sections:
    *   Top: `TrafficSensor`
    *   Middle: `SensorID: Int`, `location: String`
    *   Bottom: `collectData()`

**Q5.** In the traffic control system, a `CentralServer` manages multiple `TrafficSensor` objects, and each `TrafficSensor` may optionally be linked to a single `CameraSensor` for video data. Draw a UML class diagram showing these associations and indicate the multiplicities (0, 1, *) for each relationship.
*   **Student Drawing:**
    *   Class `CentralServer` connected to `TrafficSensor`.
    *   Relationship text: "one Central Server can have 0 or many Traffic Sensors".
    *   Multiplicity: `*` on the Sensor side.
    *   Class `TrafficSensor` connected to `CameraSensor`.
    *   Relationship text: "one Traffic Sensor can have 1 Camera Sensor".
    *   Multiplicity: `1` on the Camera side.

#### **Section 2: Frontend and Backend Development**

**Q6.** Your team needs to develop a lightweight system dashboard for field technicians to monitor traffic sensors directly from laptops or terminal devices in areas with limited network connectivity. The interface should allow fast data entry and display without relying on web browsers or graphical interfaces. Which of the following frontend options is the most suitable for this scenario?
*   A. Web-based GUI
*   B. Desktop GUI (Graphical User Interface)
*   **C. TUI (Text-based User Interface) [Student Selected]**
*   D. CLI (Command Line Interface)

**Q7.** The traffic control system collects high-frequency sensor data and needs to store, process, and query it efficiently on the server. Which of the following backend options is **not** suitable for this purpose?
*   A. SQL Database
*   B. NoSQL Database
*   C. In-Memory Data Store
*   **D. CSV Files [Student Selected]**

#### **Section 3: Software Architecture Design Patterns**

**Q8.** The traffic control system uses separate modules for data collection (IoT sensors), analysis (AI engine), and visualization (dashboard). These communicate through well-defined APIs. Which architectural pattern best fits this design?
*   A. Layered Architecture
*   B. Monolithic Architecture
*   **C. Microservices Architecture [Student Selected]**
*   D. Client-Server Architecture

**Q9.** The dashboard application follows the Model-View-Controller (MVC) pattern. Which of the following statements is true about its components?
*   A. The Controller handles UI rendering. (Crossed out)
*   **B. The Model manages the data and logic of the system. [Student Selected]**
*   C. The View performs data analysis. (Crossed out)
*   D. The Controller stores sensor data in the database. (Crossed out)

**Q10.** The traffic control system must respond immediately to real-time events, such as emergency vehicles approaching intersections, pedestrian button presses, or sensor-detected congestion. The system should trigger appropriate actions asynchronously without polling for changes continuously. Which architectural pattern best supports this behavior?
*   A. Layered Architecture
*   B. Microkernel Architecture
*   C. Data-Centric Architecture
*   **D. Event-Driven Architecture [Student Selected]**

---

### **Grading Summary**

**Quiz 1:**
*   **Total Score:** 16 / 20
*   **Q4:** **-2 points.** The student selected "Functional Requirement". The grader marked it incorrect. (Likely answer: Non-functional Requirement).
*   **Q6:** **-1 point.** The student matched items to Kano categories.
*   **Q8:** **0 points.** The diagram was marked with a "?" and "0". It appears to lack proper UML notation for use cases or system boundaries.
*   **Q10:** **-1 point.** Level 1 DFD. The diagram logic seems mostly sound, but a point was deducted, possibly for incorrect data flow direction or missing label conventions.

**Quiz 2:**
*   **Total Score:** 20 / 20
*   **Performance:** Perfect score. All multiple-choice answers and diagrams were marked correct with no deductions.