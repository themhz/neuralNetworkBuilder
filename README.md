# Neural Network Builder

A Vanilla JavaScript, browser-based application to visually build, configure, and execute educational neural networks.

## Features

*   **Node Types**:
    *   **Input**: Manually set input values.
    *   **Hidden**: Configure activation (ReLU, Sigmoid, Tanh, Linear) and bias.
    *   **Output**: Final layer nodes with configurable activation and bias.
*   **Visual Building**:
    *   Drag and drop nodes on an infinite canvas.
    *   **Connect** nodes by Shift + Clicking source and target.
    *   **Multi-Select**: Drag a selection box or Shift + Click to select multiple nodes.
    *   **Group Drag**: Move entire groups of selected nodes at once.
*   **Configuration**:
    *   **Edit Properties**: Right-click a node to quickly edit its value, bias, or activation function.
    *   **Connection Weights**: Click a connection line to adjust its weight. Weights are visually displayed.
    *   **Activation Functions**: Choose from ReLU, Sigmoid, Tanh, or Linear.
*   **Detailed Execution**:
    *   **Slow-Motion Run**: Control the execution speed (100ms - 2000ms per step) to visualize data flow.
    *   **Visual Feedback**: Active nodes and connections light up during processing.
    *   **Real-time Updates**: Connection weights and node activations update instantly.

## Getting Started

Since this is a single-file application, no installation or build process is required.

1.  Simply open `index.html` in any modern web browser.
2.  Start building your network!

## How to Use

### 1. Adding & Connecting Nodes
*   Use the sidebar buttons to adding **Input**, **Hidden**, or **Output** nodes.
*   Drag nodes to arrange them.
*   **Connect**: Hold `Shift` and click a source node, then click a target node to create a connection.
*   **Multi-Select**: Click and drag on empty canvas space to draw a selection box.

### 2. Configuring the Network
*   **Right-Click** a node to edit its properties in the sidebar.
    *   **Input Nodes**: Set the `Input Value`.
    *   **Hidden/Output Nodes**: Set the `Bias` and `Activation Function`.
*   **Click** a connection line to select it, then adjust the `Weight` in the sidebar.

### 3. Running the Network
*   Adjust the **Execution Speed** slider in the sidebar.
*   Click **Run Network**.
*   Watch as the network processes inputs layer-by-layer!

### 4. Editing & Deleting
*   **Delete**: Select a node or connection and press the `Delete` key or use the sidebar button.
*   **Clear Canvas**: Use the "Clear Canvas" button to remove everything and start fresh.

## Technical Details

*   **Stack**: Pure HTML5, CSS3, and Vanilla JavaScript (ES6+).
*   **Rendering**: HTML DOM for nodes, SVG for connections.
*   **Algorithm**: Uses Topological Sort (Kahn's Algorithm) to determine execution order and detect cycles.
