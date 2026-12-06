---
title: Reflection
---

## Lessons Learned

The project provided several important lessons about embedded-system design, teamwork, planning, testing, and system integration. Many of the most important lessons were learned when the original design did not work as expected and the team had to modify the design to produce a functioning system.

1. **System integration must be considered from the beginning of the design process.** Each subsystem may function correctly by itself but still fail when connected to another subsystem. Communication voltage levels, common grounds, connector pin assignments, signal polarity, and software behavior should all be agreed upon before the individual boards are designed.

2. **A simpler design is often more reliable than a more complicated design.** The original communication design used UART and formatted ASCII messages between the controllers. During development, the team determined that only binary conditions needed to be communicated between the boards. Replacing UART with dedicated HIGH/LOW GPIO signals reduced the amount of software required and made the final interface easier to test and troubleshoot.

3. **Testing should isolate one variable at a time.** Troubleshooting became much more effective when individual signals, GPIO pins, PWM outputs, and communication paths were tested separately instead of repeatedly changing the complete system. Measuring known HIGH and LOW states directly helped distinguish software problems from wiring and configuration problems.

4. **Inputs must always have defined electrical states.** During development, disconnected GPIO inputs were allowed to float, which caused unpredictable behavior on the Main Controller. Enabling internal weak pull-ups created defined fail-safe states and prevented disconnected sensor boards from unintentionally enabling system functions.

5. **Hardware and software must be developed together.** Changes to pin assignments, communication methods, signal polarity, and peripheral configuration directly affected the software. Likewise, software decisions affected how the hardware needed to be connected. Treating hardware and software as separate tasks created unnecessary integration problems.

6. **Design documentation must be updated when the design changes.** The project changed significantly from the original proposal, particularly when UART communication was replaced with digital GPIO communication and the temperature-related functionality changed to microphone-based functionality. Schematics, block diagrams, software documentation, connection tables, and reports must be updated along with the implementation or the documentation quickly becomes misleading.

7. **Built-in test features are extremely valuable.** The Main Controller was eventually given a dedicated test mode so its major functions could be demonstrated without depending on completed external sensor boards. Designing test points, spare GPIO pins, status indicators, and software test modes into a system can greatly reduce the difficulty of troubleshooting and verification.

8. **Power requirements should be calculated before finalizing the hardware.** Developing the power budget showed that the RGB LED arrays represented the largest electrical load and helped verify the ratings of the external power supply, voltage regulator, fuse, MOSFETs, and PCB power traces. The analysis also showed that reducing the number of LEDs significantly improved the available power margin.

9. **Project schedules need contingency time for redesign and integration.** A design that works on paper may require significant changes after hardware is assembled and tested. Time must be reserved for PCB problems, software debugging, communication changes, component availability, system integration, and verification rather than planning for every subsystem to work correctly on its first attempt.

10. **Team projects require planning for incomplete or late subsystem deliverables.** A subsystem that depends completely on another team member's unfinished work can prevent verification of otherwise completed work. The Main Controller's self-test capability helped reduce this dependency, but the experience demonstrated the importance of establishing intermediate deadlines, testing interfaces independently, sharing progress frequently, and developing contingency plans for critical functions.

Overall, the project demonstrated that engineering design is an iterative process rather than a straight path from the initial proposal to the final product. Some of the most valuable learning occurred when the original approach failed and the team had to identify the cause, simplify the design, and develop a solution that could be implemented with the available hardware and remaining project time.

## Recommendations for Future Students

1. **Read the entire project description, grading requirements, and expected deliverables at the beginning of the semester and continue looking ahead throughout the project so that future requirements influence the decisions being made today.**

2. **Create a complete project schedule early and set internal deadlines significantly earlier than the official due dates because PCB fabrication, software debugging, component problems, and system integration will almost always require more time than initially expected.**

3. **Agree on every inter-board interface before designing the individual subsystems, including connector pins, signal direction, voltage levels, signal polarity, communication method, common-ground requirements, and the exact meaning of every signal.**

4. **Learn how to troubleshoot hardware systematically with a multimeter, oscilloscope, test points, and small diagnostic programs because being able to prove whether a problem is caused by hardware, software, or an interface can save many hours of unnecessary redesign.**

5. **Plan for the possibility that another subsystem or teammate will not be ready when you need it by designing independent test methods, establishing intermediate accountability deadlines, keeping copies of shared technical information, and making sure your own subsystem can be demonstrated and verified without depending entirely on another person's unfinished work.**