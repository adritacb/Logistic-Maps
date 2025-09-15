# Logistic Map and Bifurcation Diagram

This project explores the fascinating dynamics of the **logistic map**, a classic example of how complex, chaotic behavior can arise from a very simple non-linear equation. The analysis is conducted in a Jupyter Notebook using `NumPy` and `Matplotlib`.

The logistic map is a model for population growth, defined by the iterative equation:

$x_{n+1} = r x_n (1 - x_n)$

Where:
-   `$x_n$` is a number between zero and one, representing the ratio of the existing population to the maximum possible population at year *n*.
-   `$r$` is a positive number representing a combined rate for reproduction and starvation.

This notebook visualizes the behavior of the map for different values of `$r$` and generates a bifurcation diagram to illustrate its famous period-doubling route to chaos.

***

## ✨ Features

-   **Time Series Visualization**: Plots the value of `$x_n$` over time for different growth rates (`$r$`), illustrating various behaviors like:
    -   Stable fixed points
    -   Periodic orbits (period-2, period-4, etc.)
    -   Chaotic behavior
-   **Bifurcation Diagram**: Generates a high-resolution bifurcation diagram, which shows the possible long-term values (fixed points, periodic orbits, or strange attractors) of the system as a function of the bifurcation parameter `$r$`.

***

## 📊 Visualizations

The notebook generates several key plots that reveal the underlying dynamics of the logistic map.

### Time Series Plots

By plotting the population ratio `$x$` over a series of iterations, we can see how the system behaves for a specific growth rate `$r$`.

| Stable Behavior (`$r=2.5$`)                                       | Chaotic Behavior (`$r=3.8$`)                                         |
| ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| For low values of `$r$`, the population quickly settles to a stable equilibrium point. | For high values of `$r$`, the system becomes chaotic, with no discernible pattern in the long term. |
| !                              | !                                |

### Bifurcation Diagram

The bifurcation diagram is the main visualization of this project. It plots the long-term values of `$x$` on the y-axis against the growth rate `$r$` on the x-axis. This reveals the stunning period-doubling cascade that leads to chaos.

-   **Fixed Points**: For `$r < 3$`, the system converges to a single stable value.
-   **Period-Doubling**: At `$r \approx 3$`, the line "bifurcates" (splits) into a 2-point orbit. This is followed by further bifurcations into 4-point, 8-point orbits, and so on.
-   **Chaos**: After `$r \approx 3.57$`, the system enters a chaotic regime with an infinite number of possible values. Within this chaos, there are also small "islands" of stability with periodic behavior.

!

***

## 🔧 Installation & Setup

To run this project on your local machine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/adritacb/Logistic-Maps.git](https://github.com/adritacb/Logistic-Maps.git)
    cd logistic-map
    ```

2.  **Create and activate a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```

***

## 🚀 Usage

The entire analysis and visualization are contained within the `logistic_maps_ms21225.ipynb` Jupyter Notebook.

1.  Start the Jupyter Notebook or JupyterLab server:
    ```bash
    jupyter notebook
    ```
2.  Open the `logistic_maps_ms21225.ipynb` file.
3.  Run the cells sequentially to execute the code and generate the plots. You can modify the parameters within the cells to explore different aspects of the logistic map.

***

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).