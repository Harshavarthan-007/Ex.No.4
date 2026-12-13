# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.• Few-shot Prompting - Chain of Thought - Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

## Name : Harshavarthan K P
## Reg No : 212224220035

## AIM

To implement and understand advanced prompt engineering techniques such as Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting using engineering case studies.

## OBJECTIVE

To design effective prompts for engineering applications such as Smart Irrigation, Drone Navigation, and Robot Path Planning, and evaluate the generated AI responses based on reasoning, correctness, and token usage.

## ALGORITHM

1. Start the experiment.
2. Select an engineering case study.
3. Identify the problem and expected output.
4. Prepare a prompt using one of the seven prompting techniques.
5. Enter the prompt into an AI tool.
6. Generate and record the AI response.
7. Repeat the process for all seven prompting techniques.
8. Test the same prompts using another AI tool.
9. Compare the responses based on reasoning, correctness, and token usage.
10. Record the evaluation scores.
11. Identify the most suitable prompting technique for each engineering application.
12. Stop the experiment.

## INTRODUCTION

Prompt engineering is the process of creating effective instructions to guide AI models in generating accurate and meaningful responses. Advanced prompting techniques help AI understand complex problems, follow examples, adopt specific roles, and generate structured solutions.

In engineering applications, AI can assist in solving practical problems, analyzing data, and supporting decision-making. In this experiment, seven prompting techniques are implemented using real-world engineering scenarios.

## ENGINEERING CASE STUDIES

### 1. Smart Irrigation System

Smart irrigation uses sensors to monitor soil moisture, temperature, and weather conditions. Based on the collected information, the system automatically controls water supply to crops.

**Example:** If soil moisture is below 30%, the irrigation system activates the water pump.

### 2. Drone Navigation

Drone navigation involves selecting a safe path for a drone to travel from one location to another. The system must consider obstacles, battery level, distance, and safety.
 
**Example:** A drone must travel to a destination while avoiding buildings and trees.

### 3. Robot Path Planning

Robot path planning helps a robot identify a safe and efficient route to reach a target location while avoiding obstacles.

**Example:** A warehouse robot must move from its starting position to a storage location without colliding with other objects.

---

## 1. ZERO-SHOT PROMPTING

### Explanation

Zero-shot prompting is a technique in which the AI is given a task without providing any examples. The AI uses its existing knowledge to understand the instruction and generate a response.

### Engineering Application: Smart Irrigation

**Prompt:**

"Design a smart irrigation system that automatically controls water supply based on soil moisture levels. Explain how sensors, controllers, and water pumps work together to reduce water wastage."

**Sample AI Output:**

A smart irrigation system uses soil moisture sensors to measure the amount of water present in the soil. The sensor sends the readings to a microcontroller. If the moisture level falls below the required limit, the controller switches ON the water pump. When the soil reaches the required moisture level, the pump is switched OFF.

This system reduces unnecessary water usage and helps maintain proper soil moisture for plant growth.

**Observation:**

The AI generates a suitable solution without requiring examples. It is useful for simple engineering problems, but the response may not include detailed design requirements unless they are specified.

---

## 2. FEW-SHOT PROMPTING

### Explanation

Few-shot prompting provides the AI with a small number of examples before asking it to solve a new problem. These examples help the AI understand the expected pattern and generate similar responses.

### Engineering Application: Smart Irrigation

**Prompt:**

"Study the following examples and provide a suitable action for the given soil moisture condition.

Example 1:
Soil moisture: 20%
Action: Turn ON the water pump.

Example 2:
Soil moisture: 60%
Action: Keep the water pump OFF.

Example 3:
Soil moisture: 45%
Action: Monitor the soil moisture.

Now solve the following:

Soil moisture: 15%
What action should the smart irrigation system take?"

**Sample AI Output:**

Soil moisture is 15%, which is below the required moisture level.

**Action:** Turn ON the water pump to supply water to the crops. Continue monitoring the moisture level and switch OFF the pump when the required level is reached.

**Observation:**

The AI follows the pattern given in the examples and generates an appropriate action. This technique is useful when an engineering system must follow predefined rules or response patterns.

---

## 3. CHAIN OF THOUGHT PROMPTING

### Explanation

Chain of Thought prompting encourages an AI model to break a complex problem into smaller steps before providing its final answer. It helps organize problem-solving and makes the solution easier to understand.

For practical use, the prompt can request a concise explanation of the important steps and the final answer rather than hidden internal reasoning.

### Engineering Application: Drone Navigation

**Prompt:**

"A drone must travel from Point A to Point B. There are buildings and trees between the two points. The drone has limited battery power. Analyze the navigation problem step by step. Identify the obstacles, explain how a safe route can be selected, consider battery limitations, and provide the final navigation plan."

**Sample AI Output:**

1. Identify the starting point and destination.
2. Detect nearby buildings, trees, and other obstacles using sensors or cameras.
3. Identify possible safe paths around the obstacles.
4. Estimate the distance and battery required for each possible route.
5. Select a safe route that is within the available battery capacity.
6. Continuously monitor the drone's position and update the route if an obstacle appears.

**Final Solution:**

The drone should follow a collision-free route that avoids buildings and trees while maintaining sufficient battery power to reach its destination safely.

**Observation:**

The AI divides a complex navigation problem into smaller steps. This makes the solution easier to follow and helps identify important factors affecting drone movement.

---

## 4. PERSONA PATTERN

### Explanation

Persona prompting assigns a specific role or identity to the AI. The AI responds based on the knowledge, responsibilities, and communication style associated with that role.

### Engineering Application: Robot Path Planning

**Prompt:**

"Act as a robotics engineer with experience in autonomous mobile robots. A warehouse robot needs to move from its starting position to a target location while avoiding obstacles. Suggest a suitable path-planning method and explain how the robot can detect obstacles and select a safe route."

**Sample AI Output:**

As a robotics engineer, I recommend using the A* path-planning algorithm for this application.

The robot can use LiDAR, ultrasonic sensors, or cameras to detect obstacles in its surroundings. A map of the warehouse can be used to identify possible routes.

The A* algorithm evaluates possible paths using the distance already travelled and an estimated distance to the target. It selects an efficient route while avoiding blocked areas.

**Observation:**

The AI responds from the perspective of a robotics engineer and provides a technical solution. This technique is useful when answers require domain-specific knowledge.

---

## 5. REVERSE PROMPTING

### Explanation

Reverse prompting is a technique in which the AI is asked to generate or suggest a suitable prompt based on a given objective, problem, or expected output. The generated prompt can then be used to obtain a more detailed response.

### Engineering Application: Smart Irrigation

**Prompt:**

"I want to develop a smart irrigation system that uses soil moisture sensors, temperature sensors, and a microcontroller to control water supply automatically. Create an effective and detailed AI prompt that can be used to obtain the system architecture, required components, working process, and advantages."

**Sample AI Output:**

**Generated Prompt:**

"Act as an agricultural automation engineer. Design a smart irrigation system using soil moisture sensors, temperature sensors, a microcontroller, and a water pump. Explain the system architecture, list the required hardware components, describe the working process, and suggest methods to reduce water wastage. Present the solution in a structured format."

**Observation:**

The AI creates a detailed prompt from the given project idea. This technique is useful when users know their objective but are unsure how to write an effective prompt.

---

## 6. GRAPH PROMPTING

### Explanation

Graph prompting represents information using nodes and connections. It helps the AI understand the relationships between different components, processes, or decisions in an engineering system.

A graph can represent the movement of a robot, the connection between sensors and controllers, or the possible routes between locations.

### Engineering Application: Robot Path Planning

**Prompt:**

"Represent a robot path-planning problem as a graph. Consider the following locations:

A – Starting Point  
B – First Junction  
C – Second Junction  
D – Obstacle Area  
E – Destination

The available connections are A-B, A-C, B-D, C-E, and D-E. The robot must avoid the obstacle area D. Identify a possible safe path from A to E and explain the result."

**Sample AI Output:**

The locations are represented as nodes, and the connections are represented as edges.

- A is the starting node.
- E is the destination node.
- D represents the obstacle area and must be avoided.
- The robot can travel through the connection A-C-E.

**Final Path:**

A → C → E

**Observation:**

The AI identifies the relationship between different locations and selects a route that avoids the obstacle node. Graph prompting is useful for navigation, network design, and route optimization.

---

## 7. ACTIVE PROMPTING

### Explanation

Active prompting is a technique in which the AI identifies missing or important information and asks questions to obtain the details needed to solve a problem. It improves the relevance of the final response by reducing assumptions.

### Engineering Application: Drone Navigation

**Prompt:**

"Help me design a drone navigation system. Before suggesting a navigation method, ask me important questions about the drone's battery capacity, destination distance, obstacle types, available sensors, and operating environment. After collecting the details, suggest a suitable navigation approach."

**Sample AI Output:**

To recommend a suitable drone navigation system, I need the following information:

1. What is the maximum flight time or battery capacity of the drone?
2. How far does the drone need to travel?
3. What obstacles may be present in the environment?
4. Which sensors are available, such as GPS, LiDAR, or cameras?
5. Will the drone operate indoors or outdoors?

**Observation:**

The AI asks relevant questions before providing a solution. This technique is useful for engineering projects where the requirements are incomplete or depend on environmental conditions.

---

## COMPARISON OF SEVEN PROMPTING TECHNIQUES

| Prompting Technique | Main Purpose | Engineering Application |
|---|---|---|
| Zero-shot Prompting | Solves a task without examples. | Smart Irrigation |
| Few-shot Prompting | Uses examples to guide the response. | Smart Irrigation |
| Chain of Thought | Breaks a problem into smaller steps. | Drone Navigation |
| Persona Pattern | Assigns a specific expert role to AI. | Robot Path Planning |
| Reverse Prompting | Generates a prompt from a given objective. | Smart Irrigation |
| Graph Prompting | Represents relationships using nodes and edges. | Robot Path Planning |
| Active Prompting | Asks questions to collect missing information. | Drone Navigation |

---

## EVALUATION OF AI OUTPUT

The AI-generated responses are evaluated using three important criteria.

### 1. Reasoning

Reasoning measures how logically the AI understands the problem and develops a solution. A good response should identify the important factors and explain the steps clearly.

### 2. Correctness

Correctness measures whether the generated answer is technically appropriate and matches the given engineering requirements. The solution should avoid incorrect assumptions and unsafe recommendations.

### 3. Token Usage

Token usage measures the amount of text processed and generated by the AI. A prompt that produces a short and accurate answer generally uses fewer tokens than one that produces a long explanation.

## SAMPLE EVALUATION TABLE

The following scores are illustrative examples for understanding the evaluation method. Actual scores and token counts should be recorded after testing the same prompts in the selected AI tools.

**Scoring scale:**
- 1 – Poor
- 2 – Fair
- 3 – Average
- 4 – Good
- 5 – Excellent

| Prompting Technique | Reasoning (5) | Correctness (5) | Token Usage (5) |
|---|---:|---:|---:|
| Zero-shot | 3 | 4 | 5 |
| Few-shot | 4 | 4 | 4 |
| Chain of Thought | 5 | 4 | 3 |
| Persona Pattern | 4 | 4 | 4 |
| Reverse Prompting | 4 | 4 | 3 |
| Graph Prompting | 4 | 4 | 3 |
| Active Prompting | 5 | 4 | 3 |

**Note:** For token usage, a higher score means more efficient use of tokens, not a higher token count. Actual token counts depend on the AI model and its tokenizer. Some tools do not display token counts directly, so use their usage information if available or record an estimated count separately.

## COMPARISON OF AI TOOLS

The same seven prompts can be tested using ChatGPT and Google Gemini.

| Evaluation Criteria | ChatGPT | Google Gemini |
|---|---|---|
| Reasoning | Evaluate how clearly it explains the solution. | Evaluate how clearly it explains the solution. |
| Correctness | Check whether the engineering solution is technically valid. | Check whether the engineering solution is technically valid. |
| Token Usage | Record input and output tokens if available. | Record input and output tokens if available. |
| Response Quality | Check clarity and relevance. | Check clarity and relevance. |
| Instruction Following | Check whether it follows the requested prompt structure. | Check whether it follows the requested prompt structure. |

### AI TOOL EVALUATION SCORECARD

| Criteria | ChatGPT Score | Gemini Score |
|---|---:|---:|
| Reasoning | To be evaluated | To be evaluated |
| Correctness | To be evaluated | To be evaluated |
| Token Efficiency | To be evaluated | To be evaluated |
| **Total** | **Out of 15** | **Out of 15** |

The same input prompts should be used in both tools to make the comparison fair. Scores must be assigned after observing the actual responses.

---

## RESULT

Seven advanced prompt engineering techniques were implemented using Smart Irrigation, Drone Navigation, and Robot Path Planning case studies. The generated responses were studied and compared based on reasoning, correctness, and token efficiency.

## CONCLUSION

This experiment demonstrates that different prompt engineering techniques help AI solve engineering problems in different ways. Choosing a suitable prompting method improves response quality, supports better problem-solving, and helps develop effective AI-powered engineering applications.
