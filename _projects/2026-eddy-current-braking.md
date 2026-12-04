---
layout: project
title: Eddy Current Braking System for CUAir Airdrop
description: For MAE 3260 (System Dynamics), my group designed a PID-controlled eddy current brake to slow CUAir's airdrop payload to a safe landing speed, and I compared it against a passive braking system.
technologies: [Block Diagrams, Transfer Functions, PID Control, Python Simulation]
image: /assets/images/eddy_brake_block_diagram.jpg
---

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>

<div style="clear: both;"></div>

For our MAE 3260 final group project, we studied the airdrop system for CUAir, the student project team I'm on. My role was to compare the PID-controlled brake to a passive (non-PID) brake to evaluate the benefits of active control.

**MAE 3260 concepts used:** block diagrams, steady-state behavior, feedback control laws, and transfer functions.

## Introduction

CUAir's airdrop mission requires dropping a payload during flight and having it land slowly and close to a target. The payload weight (up to 3 lbs) and the environmental conditions aren't known until competition, so the team is looking at an **eddy current braking system** that continuously adapts to the payload, using an electromagnet to brake a spinning conductive disk on the payload's spool.

An eddy current is a closed loop of electrical current induced inside a conductor when it moves relative to a magnetic field. A variable current system improves the precision, accuracy, and versatility of the drop, but it needs more power than simple hook-and-latch or servo-based release systems.

Our success criteria were for the payload to land at **3 m/s or slower** and within a **50 ft (15.24 m) radius** of the target.

![Possible payload weight distribution]({{ "/assets/images/eddy_brake_weight_distribution.png" | relative_url }}){: style="max-width:100%; height:auto; display:block; margin:1em 0;"}

## Block Diagram

The inputs known before competition are the required landing speed and the drop height. A PID controller sets the electromagnet current, which passes through a current limiter to protect the aircraft's power budget. An encoder measures the spool's rotation rate, which is compared to the reference rate to close the feedback loop.

![Proposed physical system]({{ "/assets/images/eddy_brake_system.png" | relative_url }}){: style="max-width:100%; height:auto; display:block; margin:1em 0;"}

![Block diagram]({{ "/assets/images/eddy_brake_block_diagram.jpg" | relative_url }}){: style="max-width:100%; height:auto; display:block; margin:1em 0;"}

## Transfer Function

Starting from the payload's translational equation of motion and the spool's rotational equation of motion:

$$mg - T = m\ddot{x}, \qquad Tr - \tau_b = J\dot{\omega}$$

With the kinematic constraint $$\dot{x} = r\omega$$, these combine into:

$$(J + mr^2)\alpha = mgr - \tau_b$$

Using Ampere's Law, Faraday's Law, Ohm's Law, and the Lorentz Force Law, the eddy current braking torque is $$\tau_b = K_b I^2 \omega$$, where the braking constant depends on the conductor and coil geometry:

$$K_b = k_g \sigma V R^2 \left(\frac{\mu_0 N}{l_g}\right)^2$$

Linearizing about the steady operating point $$(I_0, \omega_0)$$ gives:

$$J_{eq}\,\delta\dot{\omega} + A\,\delta\omega = -C\,\delta I, \qquad A = b + K_b I_0^2, \quad C = 2K_b I_0 \omega_0$$

The PID control law acts on the rotation rate error $$e(t) = \omega(t) - \omega_{ref}(t)$$:

$$G_c(s) = \frac{\Delta I(s)}{\Delta E(s)} = K_p + \frac{K_i}{s} + K_d s$$

Substituting the controller into the linearized plant and converting spool speed to payload speed ($$v = r\omega$$) gives the closed-loop transfer function:

$$\frac{\Delta V(s)}{\Delta \Omega_{ref}(s)} = \frac{rC(K_d s^2 + K_p s + K_i)}{(J_{eq} + CK_d)s^2 + (A + CK_p)s + CK_i}$$

## Calculating PID Gains

The gains are chosen so the closed-loop poles sit far enough into the left half-plane for a fast, stable response with little oscillation. Matching the characteristic equation to the standard second-order form $$s^2 + 2\zeta\omega_n s + \omega_n^2 = 0$$, and setting $$K_d = 0$$ for now:

$$K_p = \frac{2\zeta\omega_n J_{eq} - A}{C}, \qquad K_i = \frac{\omega_n^2 J_{eq}}{C}$$

A maximum overshoot of 1.5% gives a damping ratio of $$\zeta \approx 0.8$$. The natural frequency comes from the settling time, $$\omega_n = 4/(\zeta t_s)$$, which must be short enough for the controller to settle before the payload reaches the ground.

Since the payload mass isn't known ahead of time, the gains are tuned by:

1. Calculating gains for a nominal payload mass.
2. Keeping those gains constant.
3. Simulating the nonlinear system across the full payload mass range.
4. Recording the landing speed error for each mass.
5. Adjusting the gains to minimize the worst-case error while respecting current limits.

## Comparison to a Passive Braking System

I simulated both systems across the full range of payload weights, including air drag on the 11 x 9 in. face of the payload box ($$C_d = 1.05$$) and a uniform 1 m/s wind.

**Passive braking:** With the magnet tuned for 1.58 lbs, payloads at or below 1.58 lbs land slowly enough. However, lighter payloads fall for longer, so the wind pushes them farther off target, and only payloads of 0.9 lbs or more stay within the drop radius. Only payloads between **0.9 and 1.58 lbs** pass both requirements, which is about **45%** of the expected weight distribution.

![Passive brake: landing speed vs weight]({{ "/assets/images/eddy_brake_passive_1.png" | relative_url }}){: style="width:550px; max-width:100%; height:auto; display:block; margin:1em 0;"}

![Passive brake: wind-drift error vs weight]({{ "/assets/images/eddy_brake_passive_2.png" | relative_url }}){: style="width:550px; max-width:100%; height:auto; display:block; margin:1em 0;"}

![Passive brake: success region under weight distribution]({{ "/assets/images/eddy_brake_passive_3.png" | relative_url }}){: style="width:550px; max-width:100%; height:auto; display:block; margin:1em 0;"}

**PID-controlled braking:** Every payload meets the landing speed requirement, and every payload of 0.11 lbs or more stays within the drop radius. About **99.9%** of payloads pass both requirements.

![PID brake: landing speed vs weight]({{ "/assets/images/eddy_brake_pid_1.png" | relative_url }}){: style="width:550px; max-width:100%; height:auto; display:block; margin:1em 0;"}

![PID brake: wind-drift error vs weight]({{ "/assets/images/eddy_brake_pid_2.png" | relative_url }}){: style="width:550px; max-width:100%; height:auto; display:block; margin:1em 0;"}

![PID brake: success region under weight distribution]({{ "/assets/images/eddy_brake_pid_3.png" | relative_url }}){: style="width:550px; max-width:100%; height:auto; display:block; margin:1em 0;"}

I also simulated the PID system's response over time for 0.5, 1.5, and 3 lb payloads. In each case, the descent speed overshoots briefly and settles to 3 m/s within about 3 to 4 seconds. At the max weight of 3 lbs, the coil needs about 0.6 A, which a standard 5 V source can supply as long as the coil resistance stays below about 8 Ω.

![PID system response over time]({{ "/assets/images/eddy_brake_pid_response.png" | relative_url }}){: style="max-width:100%; height:auto; display:block; margin:1em 0;"}

## Conclusion

The PID controller is a clear improvement over the passive braking system, more than doubling the range of payload weights that succeed. That margin justifies the extra complexity of sensors and electrical integration. With this analysis, CUAir can begin R&D on the drop system and verify our math and design with real hardware.
