![MRT KIT](https://www.mrt.kit.edu/img/content/20230921-AB-01-005-LinkedIn-Titelbild_2k_rdax_1240x414s.jpg)

# Institute of Measurement and Control Systems — Karlsruhe Institute of Technology (KIT-MRT)

Welcome to the GitHub organization of the [Institute of Measurement and Control Systems (MRT)](http://www.mrt.kit.edu/) at KIT.
Here you find open-source software and datasets from our research on autonomous driving, robotics, motion prediction, and related topics.
The following sections group the repositories by topic to make navigation easier.

---

## Research Repositories

### Perception & Computer Vision

| Repository | Description |
|---|---|
| [YOLinO](https://github.com/KIT-MRT/YOLinO) | You Only Line Once — anchor-free lane detection. |
| [masked-fusion-360](https://github.com/KIT-MRT/masked-fusion-360) | Self-supervised pre-training method to fuse LiDAR and camera features. |
| [latent_diffusion_face_anonymization](https://github.com/KIT-MRT/latent_diffusion_face_anonymization) | LDFA: Latent Diffusion Face Anonymization for self-driving applications. |
| [pointcloud_surface](https://github.com/KIT-MRT/pointcloud_surface) | Ground surface estimation algorithms based on point clouds. |
| [cityscapes-tl](https://github.com/KIT-MRT/cityscapes-tl) | Cityscapes traffic light extension. |
| [AAT](https://github.com/KIT-MRT/AAT) | Adversarial Attacked Teacher for domain adaptive object detection. |

### Motion Prediction & Forecasting

| Repository | Description |
|---|---|
| [future-motion](https://github.com/KIT-MRT/future-motion) | Common repo for research on motion forecasting for self-driving cars. |
| [red-motion](https://github.com/KIT-MRT/red-motion) | Transformer model for motion prediction via redundancy reduction. |
| [road-barlow-twins](https://github.com/KIT-MRT/road-barlow-twins) | Self-supervised learning method for motion prediction. |
| [ridam](https://github.com/KIT-MRT/ridam) | Recurrent Interaction-aware Driving Agent Model. |

### Planning & Decision Making

| Repository | Description |
|---|---|
| [arbitration_graphs](https://github.com/KIT-MRT/arbitration_graphs) | Hierarchical behavior models for decision-making and behavior generation in robotics. |
| [flow_drive_planner](https://github.com/einsteinguang/flow_drive_planner) | FlowDrive: moderated flow matching with data balancing for trajectory planning. |
| [mosaic](https://github.com/KIT-MRT/mosaic) | An extensible framework for composing rule-based and learned motion planners. |
| [OADF](https://github.com/KIT-MRT/OADF) | Open Automated Driving Framework. |

### Localization, Odometry & Calibration

| Repository | Description |
|---|---|
| [momo](https://github.com/KIT-MRT/momo) | Monocular Motion Estimation on Manifolds. |
| [limo](https://github.com/KIT-MRT/limo) | Lidar-Monocular Visual Odometry. |
| [viso2](https://github.com/KIT-MRT/viso2) | Libviso2 — a visual odometry library. |
| [feature_tracking](https://github.com/KIT-MRT/feature_tracking) | Framework for tracking feature matches, e.g., from libviso2. |
| [coco](https://github.com/KIT-MRT/coco) | Stereo camera online calibration with visual odometry. |
| [block_optimization](https://github.com/KIT-MRT/block_optimization) | Block optimization for stereo camera calibration using the Ceres solver. |
| [PLCC](https://github.com/KIT-MRT/PLCC) | Photometric laser-scanner to camera calibration. |
| [stargazer](https://github.com/KIT-MRT/stargazer) | Landmark-based visual indoor localization system for mobile robots. |

### Geometry & Math

| Repository | Description |
|---|---|
| [uniform_bspline](https://github.com/KIT-MRT/uniform_bspline) | C++ implementation of uniform B-splines. |
| [uniform_bspline_ceres](https://github.com/KIT-MRT/uniform_bspline_ceres) | Uniform B-spline optimization with the Ceres solver. |

### Datasets & Toolkit

| Repository | Description |
|---|---|
| [KITScenes Multimodal](https://kitscenes.com/multimodal/) | A high fidelity sensor suite and the most complete HD maps of any public autonomous driving dataset. [API](https://github.com/KIT-MRT/kitscenes) |
| [KITScenes LongTail](https://kitscenes.com/longtail/) | Long-tail driving scenarios with expert reasoning traces for evaluating vision-language and action models. |
| [KITTI Vision Benchmark Suite](http://www.cvlibs.net/datasets/kitti) | Benchmarks for stereo, optical flow, visual odometry, 3D object detection and tracking. |
| [INTERACTION Dataset](https://interaction-dataset.com/) | Naturalistic motions of traffic participants in highly interactive driving scenarios from various countries. |
| [RAIL-BENCH_toolkit](https://github.com/KIT-MRT/RAIL-BENCH_toolkit) | Official toolkit for the RAIL-BENCH benchmark suite. |
| [nuPlan language routing dataset](https://github.com/KIT-MRT/nuplan-natural-language-routing-dataset) | Natural route descriptions for nuPlan scenarios based on OSRM. |
| [can_we_trust_our_maps](https://github.com/KIT-MRT/can_we_trust_our_maps) | Map validation and verification dataset annotated from aerial imagery (ITSC 2018). |
| [Karlsruhe Object Dataset 2011](http://www.cvlibs.net/datasets/karlsruhe_objects/) | ~1000 images with bounding boxes and orientation labels for cars and pedestrians. |
| [Karlsruhe Stereo Video Sequences](http://www.cvlibs.net/datasets/karlsruhe_sequences/) | High-quality rectified stereo sequences recorded from a vehicle in Karlsruhe with GPS/IMU ground truth. |
| [Karlsruhe Velodyne SLAM Dataset](https://www.mrt.kit.edu/z/publ/download/velodyneslam/dataset.html) | Velodyne, stereo camera, and GPS/IMU recordings of a bridge-loop scenario in Karlsruhe for 3D SLAM. |
| [Specialized Cyclist Dataset](https://drive.google.com/drive/u/0/folders/1inawrX9NVcchDQZepnBeJY4i9aAI5mg9) | ~62k images for cyclist detection across diverse road and weather conditions. |

---

## External Repos

Members of MRT have also published important open-source software under external organizations, which are closely related to the institute's research.

| Repository | Description |
|---|---|
| [Lanelet2](https://github.com/fzi-forschungszentrum-informatik/Lanelet2) | HD map handling framework for automated driving, with routing, traffic rules, and ROS support. |
| [coincar-sim](https://github.com/coincar-sim) | ROS-based simulation framework for cooperatively interacting automobiles. |
| [libLanelet](https://github.com/phbender/liblanelet) | The original Lanelet map library, predecessor to Lanelet2. Parses OSM maps and supports routing. |

| Source | Description |
|---|---|
| [LIBVISO2](http://www.cvlibs.net/software/libviso/) | Fast C++ library (with MATLAB wrappers) for monocular and stereo visual odometry. |
| [LIBELAS](http://www.cvlibs.net/software/libelas/) | C++ library for efficient large-scale stereo depth map computation. |
| [LIBICP](http://www.cvlibs.net/software/libicp/) | C++ library for Iterative Closest Point fitting of 2D and 3D point clouds. |
| [LIBOMNICAL](http://www.cvlibs.net/projects/omnicam) | Calibration toolbox for quasi-central catadioptric (omnidirectional) cameras. |
| [DIRD](https://www.mrt.kit.edu/libDird.php) | Illumination-robust descriptor for visual place recognition. |
| [TriTrack2](https://www.mrt.kit.edu/software.php) | MATLAB library for 3D moving object detection and tracking using trinocular stereo. |

---

## Links

- **Institute website:** [http://www.mrt.kit.edu/](http://www.mrt.kit.edu/)
- **All repositories:** [https://github.com/orgs/KIT-MRT/repositories](https://github.com/orgs/KIT-MRT/repositories)
