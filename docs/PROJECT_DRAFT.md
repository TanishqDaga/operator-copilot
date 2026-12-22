# CAT Operator Copilot — Project Draft

## Summary

CAT Operator Copilot is an in-cab assistant for heavy-equipment operators and site managers. It combines live machine context, weather-aware planning, anomaly detection, and explainable next-best-action guidance to reduce cognitive load while keeping safety decisions transparent.

## Other Features

- **One-headline operator guidance:** Surface one prioritized action while quieting lower-priority alerts and logging them for later review.
- **Deterministic safety priority:** Always rank critical and warning safety conditions above machine issues, task guidance, weather, and productivity.
- **Weather-aware shift planning:** Model rain, wind, and visibility hazards; re-sequence sensitive tasks into safer or less disruptive time windows.
- **Live machine and job context:** Show task progress, machine speed, seatbelt state, weather, cycle status, and shift readiness.
- **Machine anomaly detection:** Compare live telemetry with working-state and idle-state baselines to identify unusual temperature, speed, fuel, or cycle behavior.
- **Task ETA forecasting:** Predict remaining task time from historical and live context and display uncertainty alongside the estimate.
- **Event and explanation feed:** Record safety, machine, planning, and shift events with concise explanations and source timestamps.
- **Personalized training:** Turn logged incidents and operational patterns into relevant micro-learning, video, and instructor-booking recommendations.
- **Shift handoff reporting:** Summarize completed work, safety events, idle fuel, productivity observations, and operator notes at shift end.
- **Manager planning controls:** Allow managers to publish schedules, pin tasks, monitor weather impacts, and override or re-sequence planned work.
- **Human review and fallback:** Keep important decisions explainable and preserve simple simulator controls when live sensors or camera detection are unavailable.

## Computer Vision Hazard Protection

Add a camera-assisted personnel hazard protection feature to the existing safety view:

- Detect people entering the cab camera's field of view with a lightweight YOLOv8n person detector.
- Track the largest person bounding box and estimate a clearly labeled, uncalibrated distance proxy.
- Calculate person approach speed and combine it with machine travel speed to estimate time-to-contact.
- Feed the result into the deterministic safety engine, which can show `SAFE`, `WARNING`, or `CRITICAL`.
- Preserve an interactive simulated distance/speed input as a fallback when camera access or vision dependencies are unavailable.
- Apply instant risk escalation and a short downgrade hold to reduce camera-driven alert flicker.

## MVP Rules

The MVP should display a warning when a person is within 8 m or time-to-contact is below 4 seconds. It should display a critical alert below 4 m or 2 seconds. Safety state and prioritization must remain rule-based; the LLM may explain an alert but must never determine its severity.

## Scope

- Browser or cab webcam frame capture
- Person detection and normalized bounding-box output
- Distance-proxy and closing-speed calculations
- Deterministic proximity and time-to-contact thresholds
- Camera, slider, and stale-reading states
- Safety-priority integration for operator guidance

## Constraints and Future Work

Camera measurement is a prototype aid, not a certified collision-avoidance system. The current distance proxy requires proper field calibration before real deployment. The production version should support calibrated depth/range sensors, multiple camera views, person tracking across frames, occlusion handling, and validated exclusion zones.
