# Milestones:

## Milestone 1: Build the Package-in-Tote Simulation

### Goal

Create the exact interview scenario in simulation:

```text
top-down RGB-D camera
        ↓
open-top tote / box
        ↓
multiple cuboid packages
        ↓
one target package surrounded by nearby packages
```

### Tasks

- [ ] Initialize PyBullet.
- [ ] Add ground plane.
- [ ] Create an open-top tote:
  - bottom panel,
  - four side walls.
- [ ] Spawn 5–10 cuboid packages inside the tote.
- [ ] Assign one package as the target.
- [ ] Give packages different colors or textures.
- [ ] Randomize package positions and yaw angles.
- [ ] Let physics settle.
- [ ] Save object IDs and metadata.

### Suggested Module Files

```text
src/package_tote_pipeline/simulation/
├── pybullet_client.py
├── scene_builder.py
├── tote_builder.py
├── package_builder.py
└── random_scene.py
```

### Important Implementation Notes

Represent the tote with simple box primitives:

```text
bottom + four walls
```

Represent packages as cuboids first. Do not start with complex meshes.

### Expected Outputs

```text
outputs/scene_overview.png
outputs/scene_metadata.json
```

### Success Criteria

- The tote is stable.
- Packages are inside the tote.
- Packages do not explode or fall through the floor.
- Target package ID is saved.
- The scene can be regenerated.

### Interview Takeaway

> I built a controlled simulated package-in-tote environment to debug the full manipulation pipeline before using real robot data.

---

## Milestone 2: Top-Down RGB-D Camera Rendering

### Goal

Render images from a top-down camera:

```text
RGB image
depth image
segmentation ID image
```

### Tasks

- [ ] Create top-down virtual camera.
- [ ] Configure camera position, target, up vector, FOV, near plane, far plane.
- [ ] Render RGB image.
- [ ] Render depth buffer.
- [ ] Render PyBullet segmentation mask.
- [ ] Save images to `outputs/`.

### Suggested Module Files

```text
src/package_tote_pipeline/simulation/camera.py
scripts/02_render_rgbd.py
```

### Camera Setup

Recommended initial camera:

```text
camera position: above tote center
camera target: tote center
camera type: top-down
FOV: 60 degrees
resolution: 640 x 480
```

### Expected Outputs

```text
outputs/01_rgb.png
outputs/02_depth.png
outputs/03_segmentation_ids.png
```

### Success Criteria

- RGB image clearly shows the tote and all visible package tops.
- Depth image has meaningful depth gradients.
- Segmentation ID image separates simulation objects.
- Target package is visible at least partially.

### Interview Takeaway

> The RGB-D camera provides RGB and depth. In simulation, I can additionally use oracle segmentation IDs to debug the perception pipeline before replacing them with learned or classical segmentation.

---

## Milestone 3: Convert Depth Image to Point Cloud

### Goal

Convert the RGB-D observation into a 3D point cloud.

### Core Formula

For each pixel `(u, v)` with depth `Z`:

```text
X = (u - cx) * Z / fx
Y = (v - cy) * Z / fy
Z = depth
```

### Tasks

- [ ] Convert PyBullet depth buffer to metric depth.
- [ ] Compute camera intrinsics from FOV and image size.
- [ ] Back-project each depth pixel to 3D.
- [ ] Create organized point cloud.
- [ ] Save full scene point cloud as `.ply`.
- [ ] Visualize point cloud in Open3D.

### Suggested Module Files

```text
src/package_tote_pipeline/perception/depth_to_pointcloud.py
src/package_tote_pipeline/perception/visualization.py
scripts/03_oracle_segmentation_demo.py
```

### Expected Outputs

```text
outputs/full_scene_pointcloud.ply
outputs/full_scene_pointcloud.png
```

### Success Criteria

- The point cloud geometry matches the tote and packages.
- The package tops appear as planar surfaces.
- The tote walls are visible.
- The coordinate frame is documented.

### Interview Takeaway

> I can convert depth images into point clouds using camera intrinsics, then transform those points into the robot/world frame using camera extrinsics.

---

## Milestone 4: Oracle Mask to Per-Package Point Clouds

### Goal

Use simulation segmentation IDs as oracle masks to extract one point cloud per package.

This is the cleanest version of:

```text
object mask + aligned depth → object point cloud
```

### Tasks

- [ ] Read segmentation ID image.
- [ ] Extract binary mask for each package ID.
- [ ] Apply mask to organized point cloud.
- [ ] Save one point cloud per package.
- [ ] Save target package point cloud.
- [ ] Visualize per-package point clouds with different colors.

### Suggested Module Files

```text
src/package_tote_pipeline/perception/oracle_masks.py
src/package_tote_pipeline/perception/mask_to_pointcloud.py
scripts/03_oracle_segmentation_demo.py
```

### Expected Outputs

```text
outputs/package_000_pointcloud.ply
outputs/package_001_pointcloud.ply
outputs/target_package_pointcloud.ply
outputs/oracle_package_clouds.png
```

### Success Criteria

- Each visible package has its own point cloud.
- Target point cloud is extracted correctly.
- The result works even with partial occlusion.

### Interview Takeaway

> Once I have an instance mask, I lift the mask pixels into 3D using the aligned depth map and camera intrinsics. This gives me one point cloud per object.

---

## Milestone 5: Classical Point-Cloud Segmentation

### Goal

Segment packages without oracle segmentation IDs.

Use geometry-based methods:

```text
workspace crop
→ plane removal
→ downsample
→ normal estimation
→ clustering
```

### Tasks

- [ ] Crop point cloud to tote workspace.
- [ ] Remove background or tote-bottom plane using RANSAC.
- [ ] Voxel downsample point cloud.
- [ ] Remove statistical outliers.
- [ ] Estimate normals.
- [ ] Cluster remaining points using DBSCAN or Euclidean clustering.
- [ ] Compare clusters against oracle masks.
- [ ] Visualize failure cases when packages touch.

### Suggested Module Files

```text
src/package_tote_pipeline/perception/pointcloud_filters.py
src/package_tote_pipeline/perception/classical_segmentation.py
scripts/04_classical_segmentation_demo.py
```

### Methods to Implement

Minimum:

- [ ] RANSAC plane segmentation.
- [ ] DBSCAN clustering.

Optional:

- [ ] Euclidean clustering.
- [ ] Region growing using normals.
- [ ] Connected components on organized depth image.
- [ ] Supervoxel oversegmentation.

### Expected Outputs

```text
outputs/classical_clusters.png
outputs/classical_cluster_000.ply
outputs/classical_cluster_001.ply
outputs/classical_segmentation_report.json
```

### Success Criteria

- Sparse packages are separated into different clusters.
- The pipeline fails gracefully when packages touch.
- Failure cases are documented.

### Interview Takeaway

> In sparse scenes, RANSAC plane removal plus DBSCAN or Euclidean clustering can separate objects. In dense clutter, touching objects may merge, so I would use RGB instance segmentation plus depth projection or a learned 3D segmentation method.

---

## Milestone 6: Optional SAM-Based RGB Segmentation

### Goal

Replace oracle masks with an off-the-shelf image segmentation method.

Pipeline:

```text
RGB image
→ SAM-style mask
→ depth projection
→ package point cloud
```

### Tasks

- [ ] Add optional SAM or SAM2 dependency.
- [ ] Load RGB image.
- [ ] Use a point prompt or box prompt for target package.
- [ ] Generate target package mask.
- [ ] Project mask into 3D using depth.
- [ ] Compare SAM mask point cloud with oracle mask point cloud.

### Suggested Module Files

```text
src/package_tote_pipeline/perception/sam_segmentation.py
scripts/04b_sam_segmentation_demo.py
```

### Expected Outputs

```text
outputs/sam_target_mask.png
outputs/sam_target_pointcloud.ply
outputs/sam_vs_oracle_comparison.png
```

### Success Criteria

- SAM mask roughly covers the target package.
- Projected target point cloud is usable for local surface analysis.
- Limitations are documented:
  - wrong mask boundaries,
  - merged nearby objects,
  - partial masks,
  - dependence on prompt quality.

### Interview Takeaway

> For cluttered scenes, I can use RGB instance segmentation such as SAM-style masks, then project the mask into 3D using aligned depth. I can refine the result using depth discontinuities or clustering.

---

## Milestone 7: Shape Representation for Each Package

### Goal

Compute useful shape representations from each package point cloud.

### Representations

For each package:

```text
segmented point cloud
surface normals
local planar patches
axis-aligned bounding box
oriented bounding box
optional mesh / convex hull / voxel grid / SDF placeholder
```

### Tasks

- [ ] Estimate surface normals.
- [ ] Compute axis-aligned bounding box.
- [ ] Compute oriented bounding box.
- [ ] Fit local planar patches.
- [ ] Compute local curvature / flatness.
- [ ] Save shape information to JSON.
- [ ] Visualize OBB and normals.

### Suggested Module Files

```text
src/package_tote_pipeline/representation/normals.py
src/package_tote_pipeline/representation/bounding_boxes.py
src/package_tote_pipeline/representation/planar_patches.py
src/package_tote_pipeline/representation/mesh_utils.py
src/package_tote_pipeline/representation/sdf_placeholder.py
scripts/05_shape_representation_demo.py
```

### Expected Outputs

```text
outputs/target_with_obb.png
outputs/target_normals.png
outputs/package_shape_info.json
```

### Success Criteria

- OBB center and dimensions are reasonable.
- Top surface normals are consistent.
- Local planar patches are detected on package faces.
- Shape representation is sufficient for suction grasping.

### Interview Takeaway

> For packages, I would start with segmented point clouds, normals, local planar patches, and oriented bounding boxes. For planning or collision checking, I can also use a mesh, voxel grid, TSDF, SDF, or ESDF.

---

## Milestone 8: Single Suction Cup Grasp Candidate Generation

### Goal

Generate suction grasp candidates for a single suction cup.

A suction grasp is represented as:

```text
contact point p
surface normal n
approach direction -n
pre-grasp point p + offset * n
```

### Tasks

- [ ] Sample visible target-package surface points.
- [ ] Estimate local normal at each sampled point.
- [ ] Fit local plane within suction cup radius.
- [ ] Compute local flatness score.
- [ ] Check sufficient support area for suction cup seal.
- [ ] Reject points near edges or depth discontinuities.
- [ ] Prefer top-facing surfaces for top-down suction.
- [ ] Rank candidates by score.
- [ ] Visualize top candidates as arrows.

### Suggested Module Files

```text
src/package_tote_pipeline/grasping/suction_candidate.py
src/package_tote_pipeline/grasping/suction_scoring.py
src/package_tote_pipeline/grasping/suction_pose.py
src/package_tote_pipeline/grasping/grasp_visualization.py
scripts/06_suction_grasp_demo.py
```

### Candidate Score

A simple first score:

```text
score =
  w_flatness * flatness_score
+ w_area * seal_area_score
+ w_normal * normal_alignment_score
+ w_boundary * boundary_distance_score
```

Hard constraints:

- local patch must be flat enough,
- enough points within suction cup radius,
- surface normal must be reachable,
- point cannot be too close to package boundary.

### Expected Outputs

```text
outputs/suction_candidates.png
outputs/selected_suction_grasp.png
outputs/suction_candidate_scores.json
```

### Success Criteria

- Top candidates appear on package top surfaces.
- Candidates near edges are rejected.
- Candidate normals are visually reasonable.
- Best grasp is interpretable.

### Interview Takeaway

> For a single suction cup, I sample surface points, estimate normals, fit local planes, check flatness and seal area, avoid edges, and score candidates by suction quality and feasibility.

---

## Milestone 9: Multi-Cup Suction Array Extension

### Goal

Extend suction grasping to a multi-cup array.

This connects to the candidate’s interview idea of selecting multiple coplanar contact points.

### Tasks

- [ ] Define a suction cup array geometry.
- [ ] Sample sets of 3 or more candidate contact points.
- [ ] Check whether contact points are nearly coplanar.
- [ ] Check whether normals are compatible.
- [ ] Check whether points fit the cup array geometry.
- [ ] Score support polygon area.
- [ ] Estimate torque stability around object center.
- [ ] Compare single-cup and multi-cup grasps.

### Suggested Module Files

```text
src/package_tote_pipeline/grasping/multicup_suction.py
scripts/06b_multicup_suction_demo.py
```

### Expected Outputs

```text
outputs/multicup_candidates.png
outputs/multicup_selected_grasp.png
```

### Success Criteria

- Multi-cup contacts lie on the same package face.
- Contacts are not too close together.
- Grasp is more stable than a single off-center suction point.
- The difference between single-cup and multi-cup suction is clearly documented.

### Interview Takeaway

> For a single suction cup, one high-quality local planar patch is enough. For a multi-cup suction array, selecting 3 or more coplanar contact points can improve stability and reduce torque.

---

## Milestone 10: Neighbor Clearance Checking

### Goal

Reject suction grasps that are locally good but globally infeasible due to nearby packages or tote walls.

### Tasks

- [ ] Build point cloud or OBB representation of neighboring packages.
- [ ] Approximate suction cup as sphere/cylinder.
- [ ] Approximate wrist/tool as simple collision geometry.
- [ ] Check approach ray from pre-grasp to contact.
- [ ] Check lift direction after grasp.
- [ ] Reject candidates whose approach/lift path is blocked.
- [ ] Visualize approach clearance.

### Suggested Module Files

```text
src/package_tote_pipeline/grasping/clearance_check.py
src/package_tote_pipeline/grasping/wrench_check.py
scripts/07_neighbor_clearance_demo.py
```

### Clearance Checks

Minimum:

```text
distance from approach line to neighbor points > suction_cup_radius + margin
```

Better:

```text
swept collision geometry of suction cup/tool vs. neighbor OBBs
```

### Expected Outputs

```text
outputs/approach_clearance.png
outputs/rejected_grasps_due_to_neighbors.png
outputs/clearance_report.json
```

### Success Criteria

- Grasp candidates blocked by nearby packages are rejected.
- At least one candidate remains in easy scenes.
- Dense scenes show meaningful failure cases.
- Rejected candidates are visualized.

### Interview Takeaway

> A suction point can be locally good but infeasible if the gripper or wrist collides with nearby packages. I would filter grasps by approach clearance, lift clearance, IK, and collision checking.

---

## Milestone 11: Wrench and Stability Checks

### Goal

Add a simple physical feasibility check for suction grasps.

### Tasks

- [ ] Estimate package mass.
- [ ] Estimate approximate center of mass from OBB.
- [ ] Compute gravity wrench.
- [ ] Compute torque caused by off-center suction point.
- [ ] Check whether suction force exceeds object weight with safety factor.
- [ ] Penalize suction points far from center of mass.
- [ ] Add simple peel-off risk score.

### Suggested Module Files

```text
src/package_tote_pipeline/grasping/wrench_check.py
scripts/07b_wrench_check_demo.py
```

### Simple Checks

Force requirement:

```text
F_suction > mass * g * safety_factor
```

Torque risk:

```text
tau = r x (mass * g)
```

where `r` is the vector from suction point to center of mass.

### Expected Outputs

```text
outputs/wrench_score_report.json
outputs/stability_visualization.png
```

### Success Criteria

- Center grasps score better than edge grasps.
- Heavy packages require higher suction force.
- Off-center grasps are penalized.
- Wrench scoring is combined with local flatness and clearance.

### Interview Takeaway

> For suction, I would check not only seal quality but also whether the grasp can resist gravity and torque during lifting.

---

## Milestone 12: Grasp Pose to TCP Pose

### Goal

Convert selected suction contact into a robot TCP pose.

### Tasks

- [ ] Define suction cup frame convention.
- [ ] Define tool center point offset.
- [ ] Align suction cup axis with surface normal.
- [ ] Compute contact pose.
- [ ] Compute pre-grasp pose offset along approach direction.
- [ ] Compute lift and retreat poses.
- [ ] Save all poses.

### Suggested Module Files

```text
src/package_tote_pipeline/kinematics/transforms.py
src/package_tote_pipeline/kinematics/tcp_offsets.py
scripts/08_ik_demo.py
```

### Pose Sequence

```text
pre-grasp pose
→ contact pose
→ lift pose
→ retreat pose
```

### Expected Outputs

```text
outputs/grasp_pose.json
outputs/pregrasp_pose.json
outputs/grasp_pose_visualization.png
```

### Success Criteria

- Contact frame is visually aligned with package surface.
- Pre-grasp pose lies above contact point.
- Lift pose moves away from the tote/packages.
- Frame conventions are documented.

### Interview Takeaway

> The suction contact point is not always the robot IK target. I need to account for the TCP/tool offset and generate pre-grasp, contact, lift, and retreat poses.

---

## Milestone 13: IK Feasibility Check

### Goal

Add a simulated robot and solve IK for the selected pre-grasp/contact/lift poses.

### Tasks

- [ ] Load robot model in PyBullet:
  - Franka Panda, UR5, or another common arm.
- [ ] Define robot base pose.
- [ ] Define end-effector link index.
- [ ] Solve IK for pre-grasp pose.
- [ ] Solve IK for contact pose.
- [ ] Solve IK for lift pose.
- [ ] Check joint limits.
- [ ] Compute simple manipulability score.
- [ ] Save IK solutions.

### Suggested Module Files

```text
src/package_tote_pipeline/kinematics/ik_pybullet.py
src/package_tote_pipeline/kinematics/ik_utils.py
scripts/08_ik_demo.py
```

### Expected Outputs

```text
outputs/ik_solution_pregrasp.txt
outputs/ik_solution_contact.txt
outputs/ik_solution_lift.txt
outputs/ik_visualization.png
```

### Success Criteria

- Robot can reach at least some selected pre-grasp poses.
- Invalid IK solutions are reported clearly.
- Joint limits are checked.
- IK solutions are not treated as unique.

### Interview Takeaway

> For a 6-DoF arm reaching a 6D pose, IK usually gives a finite set of discrete solutions, not necessarily one. I would filter those solutions by joint limits, collision, singularity, and reachability.

---

## Milestone 14: Static Collision Checking

### Goal

Add static collision checking for robot/gripper/package/tote geometry.

### Tasks

- [ ] Represent robot links using simple collision geometry or PyBullet collision shapes.
- [ ] Represent tote as boxes.
- [ ] Represent packages as OBBs or point clouds.
- [ ] Check robot self-collision if available.
- [ ] Check robot vs. tote.
- [ ] Check gripper vs. neighboring packages.
- [ ] Add safety margin.
- [ ] Save collision report.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/common/collision_checker.py
src/package_tote_pipeline/planning/common/planning_scene.py
scripts/08b_collision_check_demo.py
```

### Collision Checking Pipeline

```text
broad phase:
    reject far object pairs with bounding volumes

narrow phase:
    compute accurate distance / collision / penetration
```

### Expected Outputs

```text
outputs/static_collision_report.json
outputs/collision_scene_visualization.png
```

### Success Criteria

- Colliding poses are rejected.
- Near-collision poses can be flagged with margin.
- Collision reports identify which objects collide.
- Broad phase vs. narrow phase are documented.

### Interview Takeaway

> Collision checking usually has a broad phase using bounding volumes and a narrow phase using accurate geometry checks such as mesh collision, GJK/EPA, SDF queries, or closest-point distance.

---

## Milestone 15: Trajectory Collision Checking

### Goal

Check collisions along a motion, not only at individual configurations.

### Tasks

- [ ] Interpolate between two joint configurations.
- [ ] Check each interpolated state.
- [ ] Report first collision state.
- [ ] Add interpolation resolution based on joint distance.
- [ ] Add simple continuous-collision placeholder.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/common/trajectory.py
src/package_tote_pipeline/planning/common/collision_checker.py
scripts/08c_trajectory_collision_demo.py
```

### Expected Outputs

```text
outputs/trajectory_collision_report.json
outputs/collision_along_path.png
```

### Success Criteria

- Collision at intermediate states is detected.
- Direct interpolation failure cases are visualized.
- The difference between discrete and continuous collision checking is documented.

### Interview Takeaway

> For motion planning, checking only start and goal is insufficient. I need to check the whole path, either by discretized interpolation or continuous collision checking.

---

## Milestone 16: Full Perception-to-Grasp Demo

### Goal

Run the complete current pipeline.

### Pipeline

```text
create scene
→ render RGB-D
→ get masks
→ extract target cloud
→ compute shape representation
→ generate suction candidates
→ filter by neighbor clearance
→ check wrench stability
→ compute grasp/pre-grasp pose
→ solve IK
```

### Tasks

- [ ] Implement `scripts/09_full_pipeline_demo.py`.
- [ ] Save all intermediate outputs.
- [ ] Save final selected grasp.
- [ ] Save debug JSON.
- [ ] Save a pipeline summary figure.
- [ ] Add one command to run the full demo.

### Expected Outputs

```text
outputs/full_pipeline_summary.png
outputs/full_pipeline_debug.json
outputs/selected_grasp_pose.json
outputs/selected_pregrasp_pose.json
```

### Success Criteria

- Full demo runs with one command.
- Outputs are visually interpretable.
- Failure cases are handled gracefully.
- README includes example outputs.

### Interview Takeaway

> I built an end-to-end simulated pipeline from RGB-D perception to suction grasp pose and IK feasibility in a package-in-tote scene.

---

# Future Planning Extensions

The following milestones are placeholders for expanding the project into full planning and contact-rich manipulation.

---

## Milestone 17: Planning Module Interfaces

### Goal

Define common planner interfaces before implementing algorithms.

### Tasks

- [ ] Create `PlannerBase`.
- [ ] Create `CollisionChecker` interface.
- [ ] Create `PlanningScene` interface.
- [ ] Create `Trajectory` data structure.
- [ ] Define planner input/output format.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/common/planner_base.py
src/package_tote_pipeline/planning/common/collision_checker.py
src/package_tote_pipeline/planning/common/planning_scene.py
src/package_tote_pipeline/planning/common/trajectory.py
```

### Expected Interface

```python
trajectory = planner.plan(q_start, q_goal, planning_scene)
```

### Success Criteria

- Different planners share the same interface.
- Collision checker can be reused by RRT, PRM, and optimizers.
- Trajectory format supports interpolation and visualization.

### Interview Takeaway

> I separated planning interfaces from specific algorithms so sampling-based and optimization-based planners can share collision checking and trajectory representations.

---

## Milestone 18: RRT and RRT-Connect Placeholder

### Goal

Implement or stub a basic sampling-based global planner.

### Tasks

- [ ] Implement random joint-space sampling.
- [ ] Implement nearest-neighbor search.
- [ ] Implement extension step.
- [ ] Stop extension when collision is detected.
- [ ] Implement basic RRT.
- [ ] Implement RRT-Connect placeholder or basic version.
- [ ] Visualize tree expansion in low-dimensional test case.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/sampling_based/rrt.py
src/package_tote_pipeline/planning/sampling_based/rrt_connect.py
```

### Success Criteria

- RRT works in a 2D toy planning problem.
- RRT interface is compatible with robot joint-space planning.
- Collision-checking hook is in place.

### Interview Takeaway

> RRT grows a tree from the start configuration toward random samples. When an attempted extension hits collision, that extension stops, but the planner continues growing other branches.

---

## Milestone 19: PRM and Lazy PRM Placeholder

### Goal

Implement or stub roadmap-based planning.

### Tasks

- [ ] Sample collision-free configurations.
- [ ] Connect nearby configurations with local planner.
- [ ] Build roadmap graph.
- [ ] Connect start and goal to graph.
- [ ] Search graph using Dijkstra or A*.
- [ ] Add Lazy PRM placeholder:
  - delay edge collision checking,
  - invalidate failed edges,
  - replan.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/sampling_based/prm.py
src/package_tote_pipeline/planning/sampling_based/lazy_prm.py
```

### Success Criteria

- PRM works in a toy 2D planning environment.
- Roadmap visualization is available.
- Sparse-to-dense roadmap behavior can be demonstrated.
- Lazy edge-checking behavior is documented.

### Interview Takeaway

> PRM builds a graph or roadmap of collision-free configurations and searches that graph. It is useful when the environment is mostly fixed and many queries are needed.

---

## Milestone 20: Trajectory Optimization Placeholder

### Goal

Add structure for CHOMP/STOMP/TrajOpt-style refinement.

### Tasks

- [ ] Create base class for trajectory optimizer.
- [ ] Implement smoothness cost.
- [ ] Implement collision clearance cost placeholder.
- [ ] Add CHOMP-style gradient-based placeholder.
- [ ] Add STOMP-style noisy rollout placeholder.
- [ ] Add TrajOpt-style constrained optimization placeholder.
- [ ] Use optimizer to smooth a path returned by RRT/PRM.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/optimization_based/trajectory_optimizer_base.py
src/package_tote_pipeline/planning/optimization_based/chomp_placeholder.py
src/package_tote_pipeline/planning/optimization_based/stomp_placeholder.py
src/package_tote_pipeline/planning/optimization_based/trajopt_placeholder.py
```

### Success Criteria

- A jagged path can be smoothed in a toy example.
- Smoothness cost is visualized.
- Collision cost hook is in place.
- Optimizer interface is documented.

### Interview Takeaway

> A common pipeline is to use RRT or PRM to find an initial feasible path, then use CHOMP, STOMP, or TrajOpt-style trajectory optimization to smooth it and enforce constraints.

---

## Milestone 21: Contact-Rich Extraction Feasibility

### Goal

Reason about whether the target package can be directly lifted or requires contact-rich manipulation.

### Tasks

- [ ] Compute target package OBB.
- [ ] Compute neighboring package OBBs.
- [ ] Sweep target OBB along lift direction.
- [ ] Check collision with neighbors/tote.
- [ ] Classify extraction as:
  - direct lift feasible,
  - blocked by neighbor,
  - blocked by tote wall,
  - uncertain.
- [ ] Visualize blocked extraction path.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/contact_rich/extraction_feasibility.py
scripts/10_extraction_feasibility_demo.py
```

### Expected Outputs

```text
outputs/extraction_feasibility.png
outputs/extraction_report.json
```

### Success Criteria

- Easy scenes are classified as direct-lift feasible.
- Blocked scenes are identified.
- The blocking neighbor is reported.
- Failure cases are visualized.

### Interview Takeaway

> If direct suction extraction is blocked, the problem becomes contact-rich manipulation planning rather than just grasp detection.

---

## Milestone 22: Non-Prehensile Action Placeholders

### Goal

Add basic action primitives for manipulating nearby packages.

### Actions

```text
push neighbor package
slide target package
wiggle target during extraction
regrasp from another patch
```

### Tasks

- [ ] Define `PushAction`.
- [ ] Define `SlideAction`.
- [ ] Define `WiggleAction`.
- [ ] Define action preconditions.
- [ ] Define action effects.
- [ ] Simulate simple push in PyBullet.
- [ ] Evaluate whether clearance improves after action.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/contact_rich/push_action.py
src/package_tote_pipeline/planning/contact_rich/slide_action.py
src/package_tote_pipeline/planning/contact_rich/extraction_feasibility.py
```

### Success Criteria

- Simple push action can move a neighboring package.
- Clearance before/after push is measured.
- Action failure cases are documented.

### Interview Takeaway

> When the target is constrained by nearby objects, the robot may need non-prehensile actions like pushing or sliding to create clearance before suction extraction.

---

## Milestone 23: Learning-Guided Planning Placeholder

### Goal

Add placeholder for using learned value functions or affordance models inside planning.

### Tasks

- [ ] Define learned value function interface.
- [ ] Define affordance score interface.
- [ ] Add dummy learned-value model.
- [ ] Use learned score to rank push/slide/grasp actions.
- [ ] Document risks:
  - incorrect gradients,
  - distribution shift,
  - optimizer exploiting model error,
  - non-convexity,
  - lack of safety guarantees,
  - contact discontinuities.

### Suggested Module Files

```text
src/package_tote_pipeline/planning/contact_rich/learned_value_placeholder.py
```

### Success Criteria

- Planning can optionally use a learned heuristic.
- Hard safety constraints remain separate.
- Documentation explains limitations of learned values.

### Interview Takeaway

> Learned value functions can guide planning, but I would keep explicit constraints for collision, force, torque, and safety because learned gradients may be inaccurate or exploited by the optimizer.

---

## Milestone 24: Compliant / Admittance Control Placeholder

### Goal

Add a control placeholder for compliant package extraction.

### Tasks

- [ ] Define Cartesian servo interface.
- [ ] Define admittance controller interface.
- [ ] Add force-threshold logic.
- [ ] Add extraction behavior:
  - pull upward,
  - monitor force,
  - stop if force too high,
  - retry or wiggle if stuck.
- [ ] Simulate simplified force response if possible.

### Suggested Module Files

```text
src/package_tote_pipeline/control/cartesian_servo.py
src/package_tote_pipeline/control/admittance_control.py
src/package_tote_pipeline/control/force_thresholds.py
```

### Admittance Structure

```text
measured force/torque
        ↓
admittance controller
        ↓
position / velocity correction
        ↓
robot position controller
```

### Success Criteria

- Control interface is documented.
- Force thresholds are configurable.
- Extraction behavior can stop or adapt when resistance is high.

### Interview Takeaway

> With admittance control, I can use a position-controlled robot while still reacting to contact forces by converting force errors into motion corrections.

---

## Milestone 25: Documentation and Interview Notes

### Goal

Make the repo useful as a public skill-illustration project.

### Tasks

- [ ] Add `docs/perception_pipeline.md`.
- [ ] Add `docs/suction_grasping.md`.
- [ ] Add `docs/collision_checking.md`.
- [ ] Add `docs/planning_overview.md`.
- [ ] Add `docs/interview_notes.md`.
- [ ] Add figures/GIFs to `docs/media/`.
- [ ] Add a final demo video or GIF.
- [ ] Add “What I learned” section.

### Suggested Docs

```text
docs/
├── perception_pipeline.md
├── suction_grasping.md
├── collision_checking.md
├── planning_overview.md
├── contact_rich_extensions.md
└── interview_notes.md
```

### Success Criteria

- A reader can understand the project from README alone.
- Milestones are checked off as implemented.
- Visual outputs demonstrate progress.
- Interview notes connect project to robotics concepts.

### Interview Takeaway

> I used this project to build practical familiarity with the warehouse manipulation pipeline: segmentation, point clouds, shape representation, suction grasping, IK, collision checking, and planning.

---

# Recommended Build Order

If time is limited, follow this order:

```text
1. repo setup
2. PyBullet tote scene
3. RGB-D rendering
4. depth-to-point-cloud
5. oracle mask to target point cloud
6. Open3D shape representation
7. suction grasp candidates
8. neighbor clearance
9. IK feasibility
10. full pipeline demo
```

Then add:

```text
11. classical segmentation
12. SAM segmentation
13. collision checking
14. RRT/PRM placeholders
15. trajectory optimization placeholders
16. contact-rich pushing/sliding extensions
```

---

# Minimum Viable Demo

The smallest impressive version of this project should do:

- [ ] create tote with packages,
- [ ] render RGB-D and segmentation,
- [ ] extract target package point cloud,
- [ ] estimate normals and OBB,
- [ ] generate suction grasp candidates,
- [ ] select best suction grasp,
- [ ] visualize everything.

If you finish only this, the repo is already useful for interview preparation.

---

# Interview Summary After Completing the Project

A strong explanation would be:

> I built a simulated package-in-tote manipulation pipeline. The system renders top-down RGB-D images, extracts object masks, converts masked depth pixels into per-package point clouds, and computes shape representations such as normals, local planar patches, and oriented bounding boxes. For suction grasping, I sample visible surface points, estimate local normals, fit local planes within the suction cup radius, check flatness and seal area, avoid edges, and filter candidates by neighbor clearance and IK feasibility. I also added placeholders for sampling-based planners like RRT/PRM, optimization-based trajectory refinement like CHOMP/STOMP/TrajOpt, and future contact-rich push/slide actions when direct package extraction is blocked by nearby objects.

---

# Progress Tracker

## Core Pipeline

- [ ] Milestone 0: Repository setup
- [ ] Milestone 1: Package-in-tote simulation
- [ ] Milestone 2: RGB-D rendering
- [ ] Milestone 3: Depth-to-point-cloud conversion
- [ ] Milestone 4: Oracle mask to package point clouds
- [ ] Milestone 5: Classical point-cloud segmentation
- [ ] Milestone 6: SAM-based RGB segmentation
- [ ] Milestone 7: Shape representation
- [ ] Milestone 8: Single suction cup grasp generation
- [ ] Milestone 9: Multi-cup suction extension
- [ ] Milestone 10: Neighbor clearance checking
- [ ] Milestone 11: Wrench and stability checks
- [ ] Milestone 12: Grasp pose to TCP pose
- [ ] Milestone 13: IK feasibility
- [ ] Milestone 14: Static collision checking
- [ ] Milestone 15: Trajectory collision checking
- [ ] Milestone 16: Full perception-to-grasp demo

## Planning Extensions

- [ ] Milestone 17: Planning module interfaces
- [ ] Milestone 18: RRT and RRT-Connect placeholder
- [ ] Milestone 19: PRM and Lazy PRM placeholder
- [ ] Milestone 20: Trajectory optimization placeholder
- [ ] Milestone 21: Contact-rich extraction feasibility
- [ ] Milestone 22: Non-prehensile action placeholders
- [ ] Milestone 23: Learning-guided planning placeholder
- [ ] Milestone 24: Compliant/admittance control placeholder
- [ ] Milestone 25: Documentation and interview notes
