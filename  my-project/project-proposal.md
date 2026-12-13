# Project proposal
Degree level: Master’s 
## 1. The problem and goal

(Explain the problem you want to solve and why it matters. Describe what you
want to improve, how you will measure improvement, and which limits or
requirements must be respected. A short example can help someone outside your
field understand the problem.)

**The problem and goal in my project:**

Controllers designed in simulation may behave differently on the physical system because the model simplifies actuator dynamics, friction, delays, battery-voltage effects, and measurement noise.

The goal is a language-model-based agent that improves a Python simulation of a wheeled robot’s heading and angular velocity. The intended outcome is that a controller that converges in simulation also converges in physical experiments, with similar rise time, settling time, overshoot, and steady-state error within a defined operating range.

The main comparison is between simulated sensor outputs and measurements recorded on the robot. The simulation therefore includes motion dynamics, relevant disturbances, and measurement effects. It should reproduce systematic behavior and variability rather than an exact random-noise sequence. Controller design and testing are integral parts of the project.
Evaluation metrics
Improvement will be evaluated using:
- Trajectory agreement: differences between simulated and recorded heading and angular velocity throughout each experiment.
- Steady-state agreement: differences between simulated and measured final heading and angular velocity, averaged over a predefined final observation window.
- Transient agreement: differences in rise time, settling time, and overshoot.
- Controller performance: convergence to the target, final heading error, and remaining angular motion.
- Repeatability: variability across repeated experiments and its agreement with simulated variability.
- Efficiency: computation time, laboratory time, and the number of physical experiments.
Rise time is measured between reaching 10% and 90% of the commanded change. Settling requires both heading error and angular velocity to remain within predefined tolerances for a specified observation period. Failure to reach or settle at the target is reported explicitly.

Nonzero angular-velocity commands will also be tested, because agreement between two near-zero final velocities provides limited evidence of model accuracy. Acceptance thresholds will be selected after initial sensor characterization and repeated trials, then fixed before final evaluation.
Experimental limits
The number of physical experiments and total laboratory time are limited by budgets defined before evaluation. Laboratory time includes preparation, resets, and charging or battery replacement within the session. Offline computation is recorded separately. The same accounting applies to both compared methods.

Every physical experiment requires human approval and must respect predefined command, angular-velocity, displacement, and duration limits. Battery voltage is checked before and monitored during experiments. Below a defined minimum voltage, experiments are blocked or stopped and an error is reported. Operation resumes only after voltage returns to the permitted range and the required checks pass.

## 2. The simulator

(Describe a program or model that could simulate your system and calculate what
happens under different conditions. Explain what inputs it takes and what
results it produces. State whether it can run on your computer and accept inputs
in a text file, such as JSON or YAML. If you have not chosen a simulator yet,
name an option you want to explore and explain what you need to check.)

**The simulator in my project:**

The simulator will be implemented in Python using NumPy for numerical arrays and SciPy’s `solve_ivp` to integrate the robot dynamics. The physical platform has two driven wheels, a passive front support wheel, an Arduino controller programmed in C++, an inertial measurement unit (IMU), and a battery-voltage sensor.

Unicycle kinematics provide an initial description of planar motion. Additional dynamics describe how motor commands produce angular velocity, with heading obtained by integration. The initial focus is rotation near a fixed position, while displacement is monitored against the permitted limit.

The simulator uses Python’s built-in `json` module to read files containing experiment settings, timestamped commands, IMU measurements, and battery voltage. Outputs include simulated responses, identified models, controller parameters, and evaluation reports.

During motion, controller feedback comes from the IMU. Laboratory cameras are used for initial sensor calibration, rather than online feedback or routine model fitting. A possible future extension is to develop a state estimator using camera references.
Identification and controller tools
The agent uses SciPy’s `least_squares` to fit candidate models by minimizing the differences between simulated and measured angular velocity, subject to parameter bounds. Additional effects, such as delay, a dead zone, saturation, directional asymmetry, and battery-voltage dependence, are included explicitly when supported by the data. The simulated sensor outputs also represent relevant bias and noise.

The permitted model orders, parameter ranges, noise models, and combinations of effects are still under investigation and will be defined later.

The agent selects a controller structure such as P, PI, PD, or PID and uses SciPy’s `minimize` to tune its gains against a defined closed-loop objective, such as a weighted combination of tracking error and overshoot. The Python Control Systems Library (`python-control`) provides time-domain responses, Bode and root-locus plots, and stability margins for linear models. Its `rootlocus_pid_designer` can support manual inspection by varying one gain at a time. Controller evaluation also includes simulations with command limits and modeled nonlinearities.
Verification and measurement checks
Simulation verification. The simulator will be tested on benchmark cases with known analytical solutions, including a first-order angular-velocity step response and its integrated heading. Numerical outputs must match the analytical solutions within predefined tolerances. Repeated runs with identical inputs, settings, and random seeds must produce the same results within numerical tolerance.

Measurement sanity checks. Onboard heading and angular-velocity estimates will be compared with laboratory-camera measurements. Camera-derived angular velocity will use a documented differentiation and filtering procedure. These checks will assess bias, drift, timing alignment, and noise, while accounting for camera uncertainty. They will include the difference between steady-state angular velocity measured onboard and estimated from the cameras.

Agent identification verification. The agent’s results will be checked by manually rerunning the Python fitting routine with the same data, preprocessing, model order, input delay settings, initial parameter values, bounds, and solver settings. The manually obtained model parameters and simulated responses must match those produced through the agent within predefined numerical tolerances.

## 3. The agent's role

(Explain what the language-model-based agent will decide or change, and how it
will use the simulator's results to choose its next action. If known, list the
variables it may change and their allowed ranges. Explain what you expect the
language model to contribute: could a simple program that tries different
options and picks the best result achieve the same goal? Include one question
you still need to answer.)

**The agent in my project:**

The agent selects model structures, controller structures, and subsequent experiments. Python routines using SciPy perform numerical parameter estimation and controller tuning.

Starting from a simple model, the agent analyzes discrepancies and decides whether to change the model order or include effects such as delay, a dead zone, saturation, directional asymmetry, or battery-voltage dependence. Each proposed change is treated as a hypothesis and retained only if independent validation supports the added complexity.

The workflow is:
1. Compare recorded and simulated measurements.
2. Propose and fit a revised model.
3. Validate it by replaying recorded motor commands and testing the existing controller.
4. Select and tune a new controller when appropriate.
5. Propose informative experiments and request approval.
6. Analyze the results and recommend the next step.
Successful performance in one experiment does not end validation. Further trials may vary target angles, rotation directions, command amplitudes, and durations, or repeat previous conditions. Different surfaces may be considered later within an explicitly approved operating range.
Comparison with a method without a language model
The agent will be compared with an automated loop that evaluates predefined combinations of dynamic models and controllers using the same Python fitting and tuning routines. The baseline will follow a fixed experimental sequence, while the agent will recommend experiments adaptively based on the results, including experiments outside that sequence but within the same permitted operating range and safety limits.

Both methods will receive the same initial data, access to the same model and controller families, and comparable experimental and computational budgets. Comparison will include model accuracy, physical controller performance, the number of experiments, and computation and laboratory time.

The hypothesis is that adaptive experiment selection will help the agent identify model discrepancies and challenging operating cases more efficiently. Whether this leads to fewer experiments, faster improvement, or better final performance will be evaluated experimentally.

Final evaluation uses a common held-out experiment set that neither method uses for model updates or controller tuning.

Open question: Which model orders, parameter bounds, controller choices, and experimental ranges provide sufficient flexibility while keeping identification and testing manageable?

## Explain your project to someone outside your field

(Now describe your whole project again, as if you were explaining it to someone
from another field who has no background in your topic. For example, if you
study chemical engineering, imagine explaining it to a physicist; if you study
aeronautical engineering, imagine explaining it to someone in medicine; if you
study data science, imagine explaining it to a materials engineer. In one or two
short paragraphs, connect all three parts: the problem you want to solve, how
the simulator helps you test ideas, and what the agent will decide or change.
Use everyday language, explain any technical terms you need, and avoid
unexplained abbreviations. Do not simply copy your answers above.)

**My project in simple words:**

Imagine asking a small robot to turn by 30 degrees and stop. A computer simulation predicts a smooth turn, but the real robot may start later, turn too far, or take longer to stop. Motor behavior, friction, battery voltage, and noisy measurements can all affect the response.

I want an agent to improve the simulation so that its predicted measurements resemble those recorded on the robot, including relevant disturbances and variability. The agent uses Python tools to fit models and tune controllers, while deciding which effects to include and which experiment to try next. The aim is for a controller that settles at the target in simulation to do so in the experiment too, with similar timing, overshoot, and final error. The project will compare this adaptive process with an automated search that follows a fixed experimental sequence.
