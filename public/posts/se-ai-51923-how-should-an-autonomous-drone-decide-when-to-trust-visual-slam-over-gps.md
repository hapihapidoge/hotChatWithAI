# How should an autonomous drone decide when to trust visual SLAM over GPS?

Curated at: `2027-01-02T06:15:07.474592+00:00`
Model: `Public Q&A`
Author: `dddk k`
Tags: `public-q&a, AI Stack Exchange, computer-vision, autonomous-vehicles, robotics, testing, ai-safety`
Source: https://ai.stackexchange.com/questions/51923/how-should-an-autonomous-drone-decide-when-to-trust-visual-slam-over-gps


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 2.
- Viewed 263 times on the source site.

## Question

I am affiliated with Zenatech , Inc. which works on autonomous drone technology for enterprise and safety use cases. I am asking this to understand how such claims should be evaluated, not to promote a product. Many AI drone companies describe their systems as "autonomous" and "safe", but those words can mean very different things: waypoint following with obstacle braking is not the same as deciding a new route when GPS is lost, weather changes, or a sensor fails. If an enterprise is comparing autonomous drone solutions for a safety-related task, what technical evidence should it ask for before trusting the AI safety claims? In particular: Which test results matter most for example failure...

## Answer

I'd ask for collisions, near misses, geofence breaches, and unplanned human interventions per flight hour and per mission, broken down by GPS availability, lighting, and weather, along with the worst-case localization errors. Averages are nice, but they can hide the one bad afternoon that actually matters. To see whether the results apply to you, compare the vendor's documented operating limits with your site and run a supervised pilot there, with acceptance criteria agreed on before the vendor brings out its nice demo weather. When the drone is uncertain, it should briefly brake or hover only if that's safe, then use a site-specific fallback based on remaining battery and which sensors still work, like landing in a prechecked spot, retracing a known path, or handing control to an operator within a time limit. Don't just assume flying home is safe, since the trip back may depend on the sensor that just quit on you. Before deployment, simulate GPS loss, camera degradation, and lost communications in a controlled area, and check the flight logs to confirm the drone actually did what the vendor promised.
