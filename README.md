# Vixor 👁️
The Intelligent Visor for Industrial Automation.

Vixor (vx::) is a high-performance C++20 library designed to bridge the gap between AI algorithms and the factory floor.

Unlike academic frameworks, Vixor is built for deployment. It provides a robust DAG (Directed Acyclic Graph) pipeline that orchestrates Camera Drivers (HAL), Deep Learning Inference (TensorRT/ONNX), and Industrial Protocols (PLC/Modbus) into a unified, thread-safe workflow.

Stop rewriting data-loading loops. Equip your machinery with Vixor and focus on the logic that matters.

# Key Features

⚡ Modern Core (vx::): Built with C++20 Concepts and Coroutines for maximum performance and compile-time safety.

🚀 Zero-Copy Pipeline: Efficient vx::Image memory management ensures data flows from Camera to GPU without redundant cloning.

🏭 Battle-Tested Algorithms: Native support for YOLO26 (Detection), EfficientAD (Anomaly Detection), and Sub-pixel Geometric Matching.

🔌 Plug-and-Play: Built-in Hardware Abstraction Layer (HAL) for Hikvision, Basler, and GenICam devices.

⚙️ Industrial I/O: Direct integration with Modbus TCP/RTU and GPIO for immediate PLC communication.

# Code Snippet (Preview)

 ```
C++
#include <vixor/vixor.hpp>

int main() {
    // 1. Create the pipeline
    auto pipe = vx::Pipeline::create("Inspection_Task_01");

    // 2. Chain nodes (Camera -> AI -> Logic -> PLC)
    pipe->add_source(vx::hal::HikCamera::create("Cam_1"))
        ->then(vx::ai::YOLO26::create("weights/model.onnx"))
        ->then(vx::filter::ConfidenceGate(0.85))
        ->then(vx::io::ModbusWriter::create("PLC_01", 0x01));

    // 3. Ignite
    pipe->start();
    
    return 0;
}
 ```
