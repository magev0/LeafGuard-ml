
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://github.com/magev0/LeafGuard-ml/blob/main/LICENSE)   ![Last Commit](https://img.shields.io/github/last-commit/magev0/LeafGuard-ml)   ![Issues](https://img.shields.io/github/issues/magev0/LeafGuard-ml)   ![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)

# LeafGuard: A Deep Learning System for Plant Disease Detection & Management

LeafGuard is an AI-powered plant health system designed to help farmers, agriculturists, and plant enthusiasts detect plant leaf diseases quickly and accurately.

The project combines Deep Learning and Computer Vision techniques, using YOLOv8 for disease detection and ResNet-50 for image classification. By analyzing images of plant leaves, LeafGuard automatically identifies potential diseases and provides an intelligent approach to plant health monitoring and early detection.

## Documentation & Resources

* Full Project Documentation: [Google Docs](https://docs.google.com/document/d/11eoAMJHJyZ9cZ2btbNftsiTqk6MZY1tW/edit?usp=sharing&ouid=104399422118441291398&rtpof=true&sd=true)

## ✨ Key Features

* **High Classification Accuracy**: Achieved **98.78% accuracy** in plant disease identification using ResNet-50 with transfer learning.
<img width="921" height="402" alt="image" src="https://github.com/user-attachments/assets/dfde7736-94dc-496d-9720-2b694c2162ee" />


* **Three-Stage AI Pipeline**:

  * **YOLOv8**: Robust leaf object detection and localization.
  * **ResNet-50**: Fine-grained disease classification.
  * **Gemini 2.5 LLM**: Generates actionable disease remediation suggestions.
* **Cross-Platform Accessibility**: Fully functional on Mobile (Flutter) and Web platforms.
* **Real-Time Detection**: Immediate diagnostics and treatment plans upon image upload.
* **Comprehensive Species Library**: Access a database of **460,000+ plant species** with detailed information.
* **Health Monitoring Dashboard**: Track historical health and growth of user-defined “Tracked Plants.”

##  Technology Stack

GreenNest is built on a modular architecture with a Node.js MVC core and a dedicated Flask backend for AI.

| Component         | Technology                                 | Role                                                                |
| ----------------- | ------------------------------------------ | ------------------------------------------------------------------- |
| Backend           | Node.js (Express)      | Application logic, user authentication, data storage, API endpoints |
| AI Backend        | Flask, PyTorch, torchvision, NumPy, Pandas | Serves Deep Learning models (ResNet-50, YOLOv8)                     |
| Frontend (Web)    | EJS                                       | Web user interface                                                  |
| Frontend (Mobile) | Flutter                                    | Cross-platform development for Android & iOS                        |
| AI / LLM          | ResNet-50, YOLOv8, Gemini 2.5 LLM          | Disease classification, object detection, remediation suggestions   |
| Hosting           | GCP Compute Engine, Nginx, Cloud Buckets   | App hosting, proxy, and storage for user-uploaded images            |
| Database          | MongoDB                                    | Stores user data, scan history, and plant library                   |

##  System Architecture

The system follows a **Model-View-Controller (MVC)** design for the Node.js backend to ensure scalability, maintainability, and separation of concerns.

**High-Level Components**:

* **Users**: Interact with the Load Balancer (via Web/Mobile).
* **Load Balancer**: Routes requests efficiently.
* **Detection Service**: Core logic for request validation and coordination.
* **Triple model setup**: Processes images, performs detection, and returns results.

---

## License & Contributions

**LeafGuardML** is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

You are welcome to use, study, modify, and improve this project. However, contributions and derivative works must respect the original licensing terms.

- **Attribution:** You must retain the original copyright notices and give appropriate credit to the original project.
- **Modifications:** If you modify or improve LeafGuardML and distribute your modified version, you must make the corresponding source code available under GPL-3.0.
- **Contributions:** Improvements and modifications are encouraged to be contributed back to the original repository through Pull Requests.
- **Ownership:** You may not claim the original project, its existing implementation, or its authorship as your own.
- **Branding:** The original project name, logo, and branding must not be used to misrepresent a fork as the official LeafGuardML project.

Please respect the work behind the project and contribute to the open-source community rather than simply repackaging someone else's work.


