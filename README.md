<picture><img src="assets/overview.svg" alt="Amaia Martín Grande. Data Science and Machine Learning Engineer, AI and Backend Development. I am a Data Science and AI student. I build end-to-end Machine Learning solutions, evaluate their impact and integrate them into applications. Below: a map of my work, my five steps from data to deployment, my hotel cancellation model with a moving threshold, a qubit, New York taxi trips by hour, a MongoDB query, a message hidden in a picture, a headline sentiment gauge, what I am doing now, and my tools: Python, XGBoost, scikit-learn, Pandas, Spark, Kafka, FastAPI, Flask, MySQL, MongoDB, Docker, Qiskit, Shiny, Grafana" width="100%"></picture>

<details>
<summary><b>Play: can you beat my model?</b></summary>

It predicts which hotel bookings will be cancelled in the last 30 days before arrival. It never saw these three in training. Click your answer.

**Booking 1.** City hotel. Guest from France, booked through an online agency 20 days ahead. 3 nights in November for 2 guests, €508, no special requests.

<details>
<summary>I think it was cancelled</summary>

**Wrong.** It was not cancelled in the last 30 days. My model gave it a risk of 0.20, so it got it right.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/risk1-dark.svg"><img src="assets/risk1-light.svg" alt="Risk 0.20, threshold 0.30" width="340"></picture>

</details>

<details>
<summary>I think it was not cancelled</summary>

**Right.** It was not cancelled in the last 30 days. My model gave it a risk of 0.20, so it got it right too.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/risk1-dark.svg"><img src="assets/risk1-light.svg" alt="Risk 0.20, threshold 0.30" width="340"></picture>

</details>

**Booking 2.** City hotel. Guest from Spain, booked through a travel agency 56 days ahead. 4 nights in April for 3 guests, €480, no special requests.

<details>
<summary>I think it was cancelled</summary>

**Right.** It was cancelled. My model gave it a risk of 0.93, so it got it right too.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/risk3-dark.svg"><img src="assets/risk3-light.svg" alt="Risk 0.93, threshold 0.30" width="340"></picture>

</details>

<details>
<summary>I think it was not cancelled</summary>

**Wrong.** It was cancelled. My model gave it a risk of 0.93, so it got it right.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/risk3-dark.svg"><img src="assets/risk3-light.svg" alt="Risk 0.93, threshold 0.30" width="340"></picture>

</details>

**Booking 3.** City hotel. Guest from Portugal, booked through an online agency 4 days ahead. 2 nights in November for 2 guests, €156, 1 special request.

<details>
<summary>I think it was cancelled</summary>

**Right.** It was cancelled. My model gave it a risk of 0.10, so it got it wrong.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/risk2-dark.svg"><img src="assets/risk2-light.svg" alt="Risk 0.10, threshold 0.30" width="340"></picture>

</details>

<details>
<summary>I think it was not cancelled</summary>

**Wrong.** It was cancelled. My model gave it a risk of 0.10, so it got it wrong too.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/risk2-dark.svg"><img src="assets/risk2-light.svg" alt="Risk 0.10, threshold 0.30" width="340"></picture>

</details>

</details>

<details>
<summary><b>Play: move a qubit</b></summary>

It starts in **|0⟩**. Click a gate.

<details>
<summary><b>H</b></summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/q-0H-dark.svg"><img src="assets/q-0H-light.svg" alt="Bloch sphere with the qubit in state +" width="210"></picture>

The qubit goes to **|+⟩**. Measuring it gives 0 with 50% and 1 with 50%.

</details>
<details>
<summary><b>X</b></summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/q-0X-dark.svg"><img src="assets/q-0X-light.svg" alt="Bloch sphere with the qubit in state 1" width="210"></picture>

The qubit goes to **|1⟩**. Measuring it gives 0 with 0% and 1 with 100%.

</details>
<details>
<summary><b>Y</b></summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/q-0Y-dark.svg"><img src="assets/q-0Y-light.svg" alt="Bloch sphere with the qubit in state 1" width="210"></picture>

The qubit goes to **|1⟩**. Measuring it gives 0 with 0% and 1 with 100%.

</details>
<details>
<summary><b>Z</b></summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/q-0Z-dark.svg"><img src="assets/q-0Z-light.svg" alt="Bloch sphere with the qubit in state 0" width="210"></picture>

The qubit stays in **|0⟩**. Measuring it gives 0 with 100% and 1 with 0%.

</details>

</details>

---

**Want to try more?** Open my [interactive portfolio](https://amg00005.github.io/amg00005/) and play with my projects in your browser.

**Get in touch:** [amaiamartingrande@gmail.com](mailto:amaiamartingrande@gmail.com)
