# Q4 Reflection & Documentation Strategy

## 4.4 Technical Challenges Reflection
During system architecture development, my primary technical challenge centered around **working with reused modules**. Modifying centralized functional blocks—such as `calculateFinalMark()`—frequently introduced compilation or evaluation errors downstream in modules that shared dependency paths. 

To overcome this, I developed a structured **hierarchy chart** to visually audit module interdependencies. I paired this approach with isolating and testing modules using mockup variables before main integration, alongside implementing thorough program commenting to ensure system predictability and smooth debugging.

## 4.6 System Documentation Strategy
My internal documentation blueprint optimizes program transparent tracking through two main elements:

1. **Self-Documenting Code:** Selecting explicit identifiers paired with descriptive method headers that cleanly define names, input parameters, and structural return values.
2. **High-Level Layout Blueprints:** Utilizing IPO Charts and Hierarchy Diagrams to govern software modularity. 

This model treats standalone modules as "black boxes," allowing distributed developer groups to cleanly interface with individual codebases without wasting overhead time parsing internal mechanics, simplifying long-term enterprise software maintenance.