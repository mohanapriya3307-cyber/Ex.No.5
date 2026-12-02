

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

# **Comparative Study of AI Prompting Techniques for AI-Based Smart Traffic Management System**

## **1. Project Title**

**AI-Based Smart Traffic Management System Using Machine Learning and IoT.**

## **2. Problem Statement**

Traffic congestion is a major problem in urban areas. It causes delays, fuel wastage, air pollution and inconvenience to the public. Traditional traffic signals operate using fixed time intervals without considering the actual number of vehicles on the road.

The proposed project aims to develop an AI-based smart traffic management system that detects vehicle density, analyses traffic conditions and automatically adjusts traffic signal timings to reduce congestion.

## **3. Selected Engineering Scenario**

Develop a smart traffic management system using:

- ESP32 or Raspberry Pi.
- Traffic monitoring camera.
- Python programming.
- OpenCV for image processing.
- Machine learning for vehicle detection.
- IoT dashboard for monitoring.
- Automated traffic signal control.

## **4. Base Prompt (Naïve Prompt)**

**Prompt:**

"Suggest an AI-based solution to reduce traffic congestion using smart traffic signals."

**Sample AI-Generated Output:**

An AI-based traffic management system can use cameras to monitor vehicles on roads. The system analyses traffic density and automatically changes traffic signal timings according to the number of vehicles. This helps reduce waiting time and traffic congestion.

## **5. Improved Prompts Using Different Techniques**

### **Technique 1 – Role-Based Prompting**

**Prompt:**

"Act as an experienced AI and IoT engineer. Design an intelligent traffic management system using cameras, Python and machine learning. Explain the components, working process, system design and implementation steps."

**Sample AI Output:**

- Use cameras to capture live traffic images.
- Apply OpenCV to process traffic images.
- Detect vehicles using an object detection model.
- Calculate the traffic density on each road.
- Adjust traffic signal timings based on vehicle density.
- Display traffic information on an IoT dashboard.

### **Technique 2 – Context-Based Prompting**

**Prompt:**

"I am a third-year engineering student developing a mini project on smart traffic management. The project should detect traffic congestion at road junctions using cameras and Python. Suggest a simple and affordable system architecture with suitable hardware and software components."

**Sample AI Output:**

The proposed system consists of four main modules:

1. **Image Acquisition:** Cameras capture traffic images.
2. **Vehicle Detection:** Python and OpenCV identify vehicles.
3. **Traffic Analysis:** The system calculates vehicle density.
4. **Signal Management:** Traffic signals are adjusted according to traffic conditions.

The system can also store traffic data for future analysis.

### **Technique 3 – Step-by-Step Prompting**

**Prompt:**

"Guide me through the development of an AI-based smart traffic management project step by step. Explain problem identification, hardware selection, software requirements, architecture design, algorithm development, Python coding, testing and documentation."

**Sample AI Output:**

1. Identify the traffic congestion problem.
2. Select suitable cameras and processing hardware.
3. Install Python and OpenCV.
4. Capture traffic images.
5. Detect and count vehicles.
6. Calculate traffic density.
7. Determine suitable signal timings.
8. Test the system with different traffic conditions.
9. Prepare the final project report.

### **Technique 4 – Constraint-Based Prompting**

**Prompt:**

"Design a low-cost smart traffic management prototype using a Raspberry Pi or ESP32, a camera and Python. Keep the project suitable for third-year engineering students. Avoid expensive hardware and complicated cloud services. Explain a practical implementation method."

**Sample AI Output:**

A low-cost prototype can be developed using:

- Raspberry Pi for image processing.
- Camera module for traffic monitoring.
- Python and OpenCV for vehicle detection.
- LEDs to represent traffic signals.
- A local dashboard to display traffic information.

The prototype can use a small-scale road model to demonstrate automatic signal control.

### **Technique 5 – Few-Shot Prompting**

**Prompt:**

"Consider the following traffic conditions:

- Example 1: Road A has 5 vehicles and Road B has 15 vehicles.
- Example 2: Road A has 20 vehicles and Road B has 3 vehicles.
- Example 3: Both roads have 10 vehicles.

Based on these examples, develop an AI-based traffic management approach that adjusts signal timings according to vehicle density. Explain the decision-making process."

**Sample AI Output:**

The system compares vehicle counts on different roads and identifies the road with higher traffic density.

- If Road A has more vehicles, it receives a longer green signal.
- If Road B has more vehicles, its green signal duration is increased.
- If both roads have similar traffic, signal timings remain balanced.

Minimum and maximum signal durations should be maintained for safe traffic management.

## **6. Comparison and Evaluation Table**

The following scores are illustrative and are based on a 1–5 rating scale.

| Evaluation Criteria | Naïve  | Role   | Context | Step-by-step | Constraint | Few-shot |
| ------------------- | ------ | ------ | ------- | ------------ | ---------- | -------- |
| Relevance           | 3      | 4      | 5       | 5            | 4          | 4        |
| Accuracy            | 3      | 4      | 4       | 4            | 4          | 4        |
| Completeness        | 2      | 4      | 5       | 5            | 4          | 4        |
| Clarity             | 3      | 5      | 4       | 5            | 4          | 4        |
| Feasibility         | 3      | 4      | 4       | 4            | 5          | 4        |
| Usefulness          | 2      | 4      | 5       | 5            | 5          | 4        |
| **Total / 30**      | **16** | **25** | **27**  | **28**       | **26**     | **24**   |

## **7. Analysis and Observations**

1. Naïve prompting provided only a basic idea about traffic management.
2. Role-based prompting generated technically focused information.
3. Context-based prompting produced project-specific suggestions.
4. Step-by-step prompting provided a clear development procedure.
5. Constraint-based prompting suggested affordable components and practical solutions.
6. Few-shot prompting helped the AI understand traffic conditions through examples.

Step-by-step prompting achieved the highest illustrative score because it explained the complete project development process.

## **8. Final Selected Prompting Technique**

**Selected Technique: Context-Based + Step-by-Step Prompting**

This combination is selected because it provides project-specific guidance and explains the engineering development process in an organized manner.

## **9. Refined / Final Prompt**

**Final Prompt:**

"Act as an experienced Artificial Intelligence and IoT engineer. I am developing a mini project titled AI-Based Smart Traffic Management System using Python, OpenCV, Raspberry Pi and a traffic monitoring camera.

Help me develop this project through the following stages:

1. Explain the traffic congestion problem.
2. Identify hardware and software requirements.
3. Design the system architecture.
4. Explain traffic image collection.
5. Develop a vehicle detection algorithm.
6. Generate Python code using OpenCV.
7. Explain vehicle counting and density calculation.
8. Design an automatic traffic signal control method.
9. Prepare test cases for different traffic conditions.
10. Evaluate the system performance and limitations.
11. Prepare complete project documentation.

Keep the explanation beginner-friendly, affordable and suitable for a third-year engineering mini project. Include practical examples and explain each development stage clearly."

## **10. Engineering Validation**

The developed prototype can be evaluated using the following test cases.

| Test Case                   | Expected Result             |
| --------------------------- | --------------------------- |
| No vehicles detected        | Minimum safe signal cycle   |
| Low traffic density         | Normal signal duration      |
| Medium traffic density      | Adjusted signal duration    |
| Heavy traffic density       | Increased green signal time |
| Camera disconnected         | Camera error notification   |
| Incorrect vehicle detection | Detection error identified  |

**Validation Methods:**

- Test vehicle detection using different traffic images.
- Compare detected vehicle counts with manually counted vehicles.
- Measure vehicle detection accuracy.
- Test signal timing under different traffic conditions.
- Check system response time.
- Verify that signal changes follow safety constraints.

## **11. Conclusion**

This experiment demonstrates how different AI prompting techniques can be used to develop an engineering solution for traffic congestion.

Naïve prompting provides basic information, while role-based, context-based, step-by-step, constraint-based and few-shot prompting improve the quality and usefulness of AI-generated responses.

Context-based and step-by-step prompting together provide an effective approach for developing the proposed smart traffic management project. Practical testing and engineering validation are necessary to ensure the reliability of the system.

## **RESULT**

**The prompt for the above-mentioned engineering problem was executed successfully. Different AI prompting techniques were compared, and a suitable prompting approach was selected for developing the AI-Based Smart Traffic Management System.**


