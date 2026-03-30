# ICML 2026 Rebuttal for Submission: 31774

Below is a consolidated summary of experimental results comparing our proposed PMF-CL method against established continual learning baselines (SI, ER, DER) and an SGD baseline. 

## Experimental Setup
We test on a synthetic linear regression task. Inputs are generated from a Gaussian distribution, and we obtain noisy measurements as regression targets based on ground truth parameters. For each task *k*, the ground truth shifts slightly, simulating distinct minimizers for each continual learning task. **Note: All plotted curves and reported metrics represent the average performance across 10 independent runs using randomly generated synthetic datasets, with ±1 standard deviation.**

## Baseline Methods and References

To contextualize the performance of PMF-CL, we compare our approach against four standard baselines representing different continual learning strategies:

* **SGD (Naive Fine-Tuning):** Trains sequentially on new tasks using standard Stochastic Gradient Descent without regularization or memory. This serves as a lower bound demonstrating severe catastrophic forgetting.
* **ER (Experience Replay):** Mitigates forgetting by maintaining a fixed-size buffer of past data, randomly interleaving it with current task data during training to anchor past knowledge. *(See Chaudhry et al.)*
* **DER (Dark Experience Replay):** An advanced rehearsal method that stores past data along with their pre-softmax logits. It penalizes the current model if its outputs for past examples deviate from these stored historical logits. *(See Buzzega et al.)*
* **SI (Synaptic Intelligence):** A regularization-based method that computes per-parameter importance online. It applies a surrogate loss penalty to prevent significant updates to weights deemed critical for solving previous tasks. *(See Zenke et al.)*

---

## Part 1: Prediction Accuracy and Convergence

This row of figures displays the prediction performance (Mean Squared Error) and convergence capability of our method against the baselines.

| **Current Task Prediction Accuracy** | **Cumulative Task Prediction Accuracy** | **Parameter Learning Accuracy** |
| :--- | :--- | :--- |
| ![Current Task MSE](images/task_pred.png) | ![Cumulative MSE](images/cumulative_pred.png) | ![Parameter Error](images/param_error.png) |

### Baseline Comparison

* **(Left) Current Task Accuracy:** When measuring the prediction error (MSE) on each task independently using the model learned immediately after task *k*, PMF-CL (the bottom-most line) consistently achieves the lowest error. Crucially, as highlighted by this plot, **the PMF-CL policy does not skew its performance towards the last task, providing consistently good performance over all tasks without bias towards the most recent one.**
* **(Center) Cumulative Accuracy:** When evaluating the accumulated data prediction accuracy (the MSE of all tasks up to and including task *k*), PMF-CL establishes a clear lead by task 3 and remains the consistent winner through the final task. This demonstrates highly effective forward transfer and resistance to catastrophic forgetting. 
* **(Right) Parameter Accuracy:** This plot compares the MSE between the parameters learned after the *k*-th task and the global Pareto-optimal parameters (learned by combining all datasets together). By design, PMF-CL explicitly searches for this combined dataset optimum, successfully converging to the true Pareto-optimal solution after all 10 tasks. The baseline methods fail to converge to this global reference point.

---

## Part 2: Complexity Analysis

This section analyzes the computational trade-offs (memory and time) associated with the methods.

| **Rehearsal Memory Complexity** | **Time Complexity Comparison** |
| :--- | :--- |
| ![Memory Usage](images/memory.png) | ![Execution Time](images/time.png) |

### Memory and Time Trade-offs

* **(Left) Memory Complexity:** The memory complexity of PMF-CL is currently on par with the experience replay methods (ER, DER). In this specific experimental setting, the replay buffer size happens to match the amount of data saved by our method. However, a key advantage is that while memory for ER methods is highly setting-dependent, the memory footprint for PMF-CL is fixed based entirely on the problem size.
* **(Right) Time Complexity:** While PMF-CL demonstrates highly efficient execution time in this specific benchmark (0.11s), it is important to note that its total execution time is inherently tied to the speed of exact Singular Value Decomposition (SVD) computations. For larger scale problems, the time taken by PMF-CL can sometimes exceed the other methods due to this exact SVD overhead. However, if more efficient approximations of SVD are implemented in future work, the speed of PMF-CL can be much faster. Furthermore, any relative speed comparison heavily depends on the specific number of iterations per task chosen for the baseline methods (ER, DER, SI, and SGD).

---

**Legend for All Plots:**
* 🔴 **PMF-CL** (Red)
* 🟦 **SGD** (Blue)
* ▲ **ER** (Green)
* 🔶 **DER** (Orange)
* 🌸 **SI** (Purple)

---

### References

**[DER]** Buzzega, Pietro, et al. "Dark experience for general continual learning: a strong, simple baseline." Advances in neural information processing systems 33 (2020): 15920-15930.

**[ER]** Chaudhry, Arslan, et al. "On tiny episodic memories in continual learning." arXiv preprint arXiv:1902.10486 (2019).

**[SI]** Zenke, Friedemann, Ben Poole, and Surya Ganguli. "Continual learning through synaptic intelligence." International conference on machine learning. PMLR, 2017.
