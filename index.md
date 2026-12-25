---
layout: page
title: Home
permalink: /
---

# Shneka Muthu Kumara Swamy

**Computer Vision and Machine Learning Researcher** specializing in SLAM, 3D vision, and real-time perception.

[Email](mailto:shneka.swamy@gmail.com) · [LinkedIn](https://linkedin.com/in/shneka-m) · [GitHub (current)](https://github.com/shneka-swamy) · [GitHub (earlier projects)](https://github.com/shneka)

## About

I build computer vision, SLAM, and machine learning systems for mobile, robotic, and augmented reality applications. My work spans dynamic-scene SLAM, multi-user edge-cloud mapping, resource-efficient perception, and real-time deployment. I have also developed robotics systems with ROS and Gazebo and mentored undergraduate researchers in navigation and collaborative localization.

## Experience

### Lead AI/ML Engineer — Ally Finance (IntraEdge)
*March 2026–Present*

- Built and optimized Python ML pipelines for automated access-permission assignment, improving preprocessing and real-time inference on noisy enterprise data; evaluated malicious-user detection models using behavioral and authentication signals.
- Automated privileged-account policy checks, created a Power BI violations dashboard, and used AWS Lambda to notify account owners when checks failed. Developed the CI/CD pipeline for deployment.
- Helped build an S3-to-PostgreSQL data pipeline using Terraform. Analyzed Nucleus production metrics in Snowflake with SQL and cross-checked them against ServiceNow records.

### Postdoctoral Research Associate — New Jersey Institute of Technology
*November 2024–November 2025*

- Developed and evaluated a context-aware temporal SLAM architecture combining motion understanding and pose estimation, reducing Vision Transformer computational complexity by 4x.
- Studied distributed multi-user SLAM under compute and communication constraints, including adaptive data reduction, learned reconstruction, and optimization-based scheduling.

### Software Development Engineering Intern — Cloudadic
*September 2016–August 2017*

- Developed autonomous indoor navigation in C++ using ROS and Gazebo, integrating SLAM, localization, obstacle avoidance, and motion planning.

### Electrical Engineering Intern — TVS Lucas
*January 2014–May 2014*

- Automated starter testing with Allen-Bradley systems and PLC ladder logic, reducing manual work to one person per station.

## Publications

Paper titles link to publisher or DOI pages.

- [**SPARC: Proximity-aware Scheduling of AR Mapping and Cloud-based GenAI Upsampling for Efficient Multi-User SLAM**](https://doi.org/10.1145/3793853.3795743) — ACM MMSys 2026. Distributed edge-cloud SLAM with learned upsampling and proximity-aware scheduling, reducing multi-user AR latency by about 3x.
- [**APPEAR: Adaptive Pose Estimation for Mobile Augmented Reality**](https://doi.org/10.1109/ISMAR62088.2024.00077) — IEEE ISMAR 2024. Adaptively switched between visual odometry and SLAM, achieving 1.67x speedup and about 100 MB memory savings without loss of localization accuracy.
- [**Online Mitigation of Spatial Drift of Virtual Objects in Mobile Augmented Reality**](https://doi.org/10.1145/3672196.3673398) — ACM EMS at SIGCOMM 2024. Used camera geometry, calibration, and depth estimation to detect localization drift in about 0.7 seconds.
- [**Real-time Dynamic SLAM Using RGB Cameras for Mobile Augmented Reality**](https://doi.org/10.1145/3672196.3673402) — ACM EMS at SIGCOMM 2024. Combined temporal reasoning, semantic segmentation, and geometric clustering for dynamic scenes, with about 100x faster processing than an R-CNN baseline.
- [**Quality Evaluation of Image Segmentation in Mobile Augmented Reality**](https://doi.org/10.1007/978-3-031-63992-0_27) — MobiQuitous 2023. Introduced SegQNet, a lightweight segmentation-quality estimator for mobile AR; the resume reports 45x fewer FLOPs, 30x lower memory, 7x lower latency, and 12x lower battery use.
- [**Quality Preserving Voice Stream Multicast over Mobile Low Power Wireless Networks**](https://doi.org/10.1109/LCN52139.2021.9524944) — IEEE LCN 2021. Evaluated adaptive multi-hop voice communication and distributed admission control on an 18-node Raspberry Pi testbed.

## Selected Projects
### Robot Localization and Mapping
Implemented and tested EKF-based sensor fusion, localization, and mapping in C++ on a physical Pioneer robot with SICK LiDAR for indoor navigation and obstacle avoidance.

### Dynamic Point Cloud Streaming
Built a real-time point-cloud streaming pipeline with ZED2i stereo cameras, Unreal Engine, and Meta Quest. Explored diffusion-based point-cloud enhancement and privacy-preserving filtering for AR.

### SELECT — Collaborative Multi-User SLAM
Developed a keyframe-selection method that reduced keyframe exchanges by about 3x while preserving spatial consistency and localization.

### 6-DoF Object Pose Estimation
Implemented PoseCNN in PyTorch for RGB-D object pose estimation and evaluated translation and pose accuracy.

### Vision Transformer for Image and Video
Implemented ViT and TimeSformer architectures from scratch in PyTorch for image classification and video understanding.

### Autonomous Delivery System
Developed a ROS/Gazebo TurtleBot system integrating SLAM, localization, and motion planning for autonomous indoor delivery.

### State Estimation
Implemented Kalman Filter, Extended Kalman Filter, and Unscented Kalman Filter from scratch for estimation and control applications.

### Object Detection
Implemented Faster R-CNN in PyTorch, including the Region Proposal Network, training, inference, and evaluation pipeline.

## Education

- **Ph.D. in Computer Science**, Colorado School of Mines — 2018 - 2024 · GPA 3.91
- **M.S. in Electrical Engineering**, University of Minnesota, Twin Cities — 2014 - 2016 · CS GPA 3.5
- **B.E. in Electrical and Electronics Engineering**, Rajalakshmi Engineering College — 2010–2014 · GPA 8.82/10  
  *University Topper; Gold Medalist; First Class with Distinction*

## Skills

- **Computer vision:** Object detection, instance and semantic segmentation, temporal vision, 3D vision, multi-view geometry
- **SLAM and geometry:** SLAM, visual odometry, localization, camera calibration, pose and depth estimation, stereo vision, RGB-D
- **Robotics and AR/VR:** Sensor fusion, state estimation, LiDAR, point clouds, ROS, Gazebo, Unreal Engine, augmented reality
- **Machine learning:** PyTorch, TensorFlow, CNNs, Vision Transformers, model training and evaluation, quantization

## Mentorship, Teaching, and Service

- Mentored and technically supervised 10 undergraduate researchers at Colorado School of Mines and Duke University on robot navigation, cooperative SLAM, multi-user AR, visual-inertial navigation, and collaborative localization.
- Adjunct Faculty, Colorado School of Mines — Fundamentals of Computer Networks (2022). Taught undergraduate courses and developed assignments.
- Teaching Assistant at the University of Minnesota and Colorado School of Mines for Artificial Intelligence, Algorithms, Distributed Systems, Programming Concepts, Computer Networks, and Discrete Mathematics.
- Reviewer and subreviewer for papers and artifacts for USENIX, IMWUT, INFOCOM, and PerCom.

## Blog

I’ll add posts here as I publish them. 
