# Team Members

| Sr. No. | Name | SRN Number | Email ID |
|--------:|------|------------|----------|
| 1 | ADITYA PATIL | 01FE26BCV068 | 01fe26bcv068@kletech.ac.in |
| 2 | SUSHANT MUDHOL | 01FE26BCV083 | 01fe26bcv083@kletech.ac.in |
| 3 | PALLAVI HARIJAN | 01FE26BCV080| 01fe26bcv080@kletech.ac.in |
| 4 | KARTIK  | 01FE26BCV081 | 01fe26bcv081@kletech.ac.in |
| 5 | DEEPA ALLUR | 01FE26BCV082 | 01fe26bcv082@kletech.ac.in | 

# 🍎 Fruit Chopper Machine – Engineering Design Project

**Team Number:** 9  
**Project:** Fruit Chopper Machine

---

# ED1 – Product Definition (PD)

## 1. Introduction

The **Fruit Chopper Machine** is a compact and semi-automated food-preparation system designed to reduce the time and manual effort required for chopping fruits. The proposed project aims to provide a simple, portable, economical and user-friendly solution for fruit preparation.

The basic system consists of a fruit-holding container, motor-driven cutting assembly, power supply, safety cover, operating switch and collection container. During operation, the fruit is placed inside the container and the enclosed cutting mechanism is driven by a motor. The processed fruit is then collected in a removable container.

The main objectives of the project are:

- To reduce fruit chopping time.
- To reduce manual effort.
- To improve user safety.
- To make the machine compact and portable.
- To use easily available standard components.
- To make the prototype economical.
- To make the machine easy to clean and maintain.

The proposed design is particularly suitable as a student prototype because it combines simple mechanical, electrical and safety functions into one compact system.

<!-- Add your ED1 project image here -->
<!-- ![Fruit Chopper Machine](images/fruit-chopper.jpg) -->

---

## 2. Need Identification

| No. | Question | Answer | Objective | Function | Constraint |
|---:|---|---|:---:|:---:|:---:|
| 1 | Why do we want a fruit chopper machine? | It reduces wastage of time. | ✓ |  |  |
| 2 | How does it help reduce wastage of time? | It is automated and uses sensors. |  | ✓ |  |
| 3 | How much electricity does it consume? | It uses a low-voltage power supply suitable for the motor. |  |  | ✓ |
| 4 | Is it portable? | It is portable and user friendly. | ✓ |  |  |
| 5 | Is it safe to use? | It is designed for safer operation with protective features. | ✓ |  |  |
| 6 | What is the main purpose of the machine? | To chop fruits quickly and uniformly. |  | ✓ |  |
| 7 | How does the machine work? | A motor drives the enclosed cutting mechanism. | ✓ |  |  |
| 8 | What type of motor is used? | A small DC motor can be used. |  |  | ✓ |
| 9 | What is the power source? | Battery or low-voltage DC supply. |  |  | ✓ |
| 10 | Is it easy to operate? | Yes, it is simple to operate. | ✓ |  |  |
| 11 | Does it save human effort? | Yes, it reduces manual chopping effort. | ✓ |  |  |
| 12 | Can it chop different fruits? | Yes, it can chop suitable soft and medium fruits. |  | ✓ |  |
| 13 | Can the chopping size be controlled? | The size can be influenced by the cutting arrangement and operating time. |  | ✓ |  |
| 14 | Is it easy to clean? | Yes, removable parts make cleaning easier. | ✓ |  |  |
| 15 | Is it eco-friendly? | It can use low electrical power and reduce fruit wastage. |  | ✓ |  |
| 16 | Is it cost effective? | Yes, a simple design can be made at low cost. |  |  | ✓ |
| 17 | Is it noisy? | Suitable motor selection can help reduce noise. | ✓ |  |  |
| 18 | What is the expected capacity? | It can process a small quantity of fruit at a time. |  | ✓ |  |
| 19 | What materials are required? | Motor, cutting assembly, container, power source, switch and supporting frame. | ✓ |  |  |
| 20 | What is the main benefit? | It saves time and effort and provides quick fruit chopping. |  | ✓ |  |

---

## 3. Problem Definition

The preparation of fruits for cooking, salads, juices, desserts and food processing often requires manual cutting and chopping. Manual fruit chopping is time-consuming, requires continuous human effort and may result in inconsistent piece sizes.

Therefore, there is a need for a **compact, economical, portable and safer fruit-chopping machine** that can reduce preparation time and manual effort while being easy to operate, clean and maintain.

---

## 4. Direct Solutions for Need Statements

| Need Statement | Direct Design Solution | Expected Benefit |
|---|---|---|
| Reduce chopping time | Use a motor-driven cutting mechanism | Faster preparation |
| Reduce manual effort | Automate the chopping process | Less physical effort |
| Improve safety | Provide a cover and locking system | Safer operation |
| Easy to operate | Use a simple ON/OFF switch | User-friendly operation |
| Portable | Keep the design compact and lightweight | Easy transportation |
| Low power requirement | Select an appropriately rated low-voltage motor | Suitable for a small prototype |
| Easy cleaning | Use removable bowl and collection container | Easy maintenance |
| Uniform chopping | Use a balanced cutting arrangement | More consistent pieces |
| Low cost | Use standard, locally available components | Economical prototype |
| Reduce wastage | Use an appropriately sized holding container | Better utilization of fruit |
| Easy maintenance | Use detachable components | Simple servicing and cleaning |

---

# ED2 – Concept Development (CD)

## Activity 1 – Functions from User and Designer Perspective

| No. | Functions from User Perspective | Functions from Designer Perspective |
|---:|---|---|
| 1 | Put fruit into the machine | Provide a fruit-feeding opening |
| 2 | Hold the fruit | Provide a stable holding chamber |
| 3 | Chop the fruit | Provide an enclosed cutting mechanism |
| 4 | Get uniform pieces | Maintain suitable cutting arrangement and speed |
| 5 | Operate the machine easily | Provide a simple ON/OFF switch |
| 6 | Save time | Use a suitable motor-driven mechanism |
| 7 | Avoid injury | Provide a safety cover/guard |
| 8 | Prevent fruit from spilling | Provide a closed chopping chamber |
| 9 | Collect chopped fruit | Provide a removable collection bowl |
| 10 | Store the machine easily | Make the design compact and lightweight |
| 11 | Clean the machine easily | Provide removable and washable parts |
| 12 | Minimise noise | Use a low-noise motor and reduce vibration |
| 13 | Chop different types of fruit | Provide suitable cutting settings |
| 14 | Operate safely | Provide insulated and protected electrical components |
| 15 | Prevent the machine from moving | Provide a non-slip base or rubber feet |
| 16 | Check the chopping process | Provide a suitable cover/window arrangement |
| 17 | Assemble the machine easily | Provide simple and user-friendly assembly |
| 18 | Maintain the machine easily | Provide access to serviceable components |
| 19 | Reduce power consumption | Use an energy-efficient motor |

---

## Activity 2 – Function Tree

```text
                         FRUIT CHOPPER MACHINE
                                  |
        -----------------------------------------------------
        |                    |               |              |
   Handle Fruit        Chop Fruit        Provide Power   Ensure Safety
        |                    |               |              |
   Fruit opening      Enclosed cutting     DC motor      Safety cover
   Holding chamber     mechanism           Power supply  Locking system
        |
   Collect Fruit
        |
   Removable bowl

        -----------------------------------------------------
        |                    |               |
   Easy Operation      Easy Cleaning    Stable Support
        |                    |               |
   ON/OFF switch       Removable parts   Base/frame
   Simple controls     Washable parts    Rubber feet