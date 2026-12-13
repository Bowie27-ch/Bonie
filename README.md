# Guobin Shi

M.S. Software Engineering student at Carnegie Mellon University Silicon Valley with a background in machine learning, computer vision, and robotics. I build AI-enabled systems that connect models with reliable software and real-world workflows.

[LinkedIn](https://www.linkedin.com/in/guobin-shi-857910420/) · [Email](mailto:guobins@andrew.cmu.edu) · Mountain View, California

Seeking Summer 2027 Software Engineering or ML Engineering internships.

## Fall 2026 at CMU

Course projects built in team repositories that stay private under course policy. Screenshots below come from local demo runs with sample data; code walkthroughs are available on request.

### Emergency Social Network — Full-Stack Web Application

`Node.js` `Express` `MongoDB` `JavaScript` `Server-Sent Events` `JWT` `Jest` `OpenAPI` `GitHub Actions`

Full-stack developer on a 5-person Agile team building an emergency social network over five iterations on a layered routes–controllers–models–DAO architecture. I authored 36 commits (~14K lines added) across join, login/logout, private chat, announcements, emergency equipment lending and user-profile administration; secured sessions with bcrypt and JWT in HttpOnly/SameSite cookies with server-enforced role privileges; delivered real-time chat and announcements with the Observer pattern and Server-Sent Events; and documented the REST API with Swagger UI. I also expanded unit coverage in the team's ~500-case Jest suite and refactored complex units against Sigrid maintainability analysis in CI.

| Community directory with live status | Private chat | Emergency equipment lending |
| :---: | :---: | :---: |
| <img src="assets/esn-home.png" width="280" alt="ESN community directory"> | <img src="assets/esn-private-chat.png" width="280" alt="ESN private chat"> | <img src="assets/esn-equipment.png" width="280" alt="ESN equipment lending"> |

### Reliable LLM-Based Code Vulnerability Detection

`Python` `Google Vertex AI` `Gemini` `JSON Schema` `Evaluation`

Pipeline lead on a 2-person research project. A two-stage pipeline makes a binary safe/vulnerable decision for a C/C++ function, then classifies the CWE only for vulnerable code, with both stages enforced by JSON response schemas. In a paired 100-function experiment (DiverseVul-derived, 5 CWE classes), the parse-valid output rate rose from 12% for the free-form baseline to 100%, with 61.9% precision, 52.0% recall and 56.5% binary F1. Every run logs prompts, raw responses, parser hashes and Git revisions for reproducibility.

<img src="assets/llm-vuln-results.png" width="720" alt="Output validity and candidate confusion matrix">

### FormCheck — AI Exercise-Form Feedback

`Python` `FastAPI` `React` `MediaPipe` `scikit-learn` `LightGBM` `Docker`

A 5-person team system that assesses exercise form from video for five exercises, with a FastAPI service, React UI and optional local LLM feedback. I added the forward lunge (EC3D) as the fifth exercise: projected multi-view poses, 153 body-normalized features and noise-augmented training raised held-out-person macro-F1 from 0.754 to 0.776 on clean inputs and from 0.701 to 0.765 on noisy inputs. I also built the automatic exercise-routing experience in the web app and ran augmentation studies under predeclared adoption rules.

| Web app | Forward lunge results |
| :---: | :---: |
| <img src="assets/formcheck-upload.png" width="400" alt="FormCheck web app"> | <img src="assets/formcheck-lunge-results.png" width="400" alt="Forward lunge macro-F1 before and after augmentation"> |

## Featured Projects

### [Vision-Guided Pick-and-Place with Franka Panda](https://github.com/Bowie27-ch/Bonie/tree/main/projects/robotics/franka-vision-pick-place)

`ROS 2` `Python` `OpenCV` `TF2` `MoveIt 2` `Gazebo` `ros2_control`

An autonomous perception-planning-control pipeline for a Franka Panda arm with an Allegro Hand. The system detects colored objects, transforms camera observations into robot coordinates, plans collision-aware motion, executes pick-and-place tasks, and logs trajectories and endpoint error. The repository includes a representative experiment and visualization.

### [Transformer Chinese-to-English Translation](https://github.com/Bowie27-ch/Bonie/tree/main/projects/nlp/transformer-zh-en-translation)

`TensorFlow` `NLP` `Transformer` `Multi-Head Attention` `Python`

A from-scratch encoder-decoder Transformer with Chinese preprocessing, positional encoding, masking, multi-head attention, learning-rate scheduling, checkpointing, inference, and attention visualization. Large checkpoints and the parallel corpus are intentionally excluded.

### [WeChat Team Builder Mini Program](https://github.com/Bowie27-ch/Bonie/tree/main/projects/wechat/wechat-team-builder)

`JavaScript` `WeChat Mini Program` `CloudBase` `Serverless` `Document Database`

A native WeChat Mini Program that lets students create, browse, and join teams. It uses CloudBase functions for caller identification and database operations, with client-side validation and a lightweight profile workflow. Private AppID and environment configuration are excluded.

## Research

- **Machine-Learning Surrogate Modeling and Aerodynamic Optimization** — led the machine-learning workstream for a 360-configuration CFD dataset and integrated the selected surrogate model with a bounded genetic algorithm. Manuscript submitted to *Engineering Applications of Artificial Intelligence*.
- **Multimodal Medical Robot for Ovarian Tumor Diagnosis** — evaluated deep-learning classifiers, used Grad-CAM to investigate spurious correlations, and introduced YOLOv8-based lesion localization.
- **AI for Renal-Stone Detection and Segmentation** — developed YOLOv8 and nnU-Net v2 workflows during an internship at the Seventh Affiliated Hospital of Sun Yat-sen University. Clinical images and data are not included in this public repository.

## Publication

H. Yang, Y. Lei, J. Hu, and G. Shi, “Aerodynamic optimization of an externally tilted hex-rotor hovering unmanned aerial vehicle,” *Journal of Zhejiang University-SCIENCE A*, vol. 27, no. 6, pp. 610–624, 2026. [DOI](https://doi.org/10.1631/jzus.A2500352)

## Technology

- **Languages:** Python, JavaScript, HTML/CSS, C, SQL
- **Backend and web:** Node.js, Express, FastAPI, REST APIs, Server-Sent Events, MongoDB, React, Vue.js
- **Testing and DevOps:** Jest, pytest, Git, GitHub Actions, Docker, OpenAPI/Swagger, Render, Linux
- **Machine learning and LLMs:** PyTorch, TensorFlow, scikit-learn, LightGBM, XGBoost, YOLOv8, nnU-Net v2, Grad-CAM, Google Vertex AI (Gemini)
- **Robotics:** ROS 2, MoveIt 2, Gazebo, OMPL, TF2, ros2_control
- **Other:** PyQt, Unity, 3D Slicer

## Education

- **Carnegie Mellon University Silicon Valley** — M.S. in Software Engineering, expected December 2027
- **Sun Yat-sen University** — B.S. in Intelligent Science and Technology, 2026
