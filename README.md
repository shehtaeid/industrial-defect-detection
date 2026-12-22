# Industrial Defect Detection - ResNet18 + Multi-Scale Features

Course project for ELE 261 (Image Processing), Faculty of Engineering, New Ismailia National University.

Anomaly-detection pipeline for industrial visual inspection on the Bottle category of the MVTec AD benchmark. Instead of training on defect examples, the system models what a normal product looks like: a frozen ResNet18 backbone supplies patch descriptors, a memory bank of 1,200 normal patches scores each test patch by nearest-neighbor distance, and validation-calibrated thresholds turn the score map into a defect mask.

Two feature configurations are compared: layer4 only (512 channels) against multi-scale layer2 + layer3 + layer4 (896 channels at 32x32). Multi-scale features improved pixel F1 from 57.1% to 69.4% and IoU from 40.0% to 53.1%, with 96.8% image-level F1 on 83 test images. Exported masks, anomaly maps and color heatmaps are rendered in Blender as a holographic display concept.

Team: Ammar Hassan Ahmed, Elshahat Ibrahim Eid, Ammar Hamida Ibrahim.
Supervisor: Dr. Ahmed Magdy.

Files: the full technical report (PDF) is in this repository.
