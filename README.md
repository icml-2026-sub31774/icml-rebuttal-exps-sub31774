# ICML 2026 Rebuttal for Submission: 31774

Below is a consolidated summary of experimental results comparing our proposed PMF-CL method against established continual learning baselines (SI, ER, DER) and an SGD baseline. 

## Experimental Setup
We test on a synthetic linear regression task. Inputs are generated from a Gaussian distribution, and we obtain noisy measurements as regression targets based on ground truth parameters. For each task *k*, the ground truth shifts slightly, simulating distinct minimizers for each continual learning task. **Note: All plotted curves and reported metrics represent the average performance across 10 independent runs using randomly generated synthetic datasets, with ±1 standard deviation.**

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