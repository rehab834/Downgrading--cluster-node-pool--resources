# Downgrading--cluster-node-pool--resources
📘 Downgrading Kubernetes Cluster Node Pool Resources
Context

From a real production task, I faced the need to reduce the CPU resources of a Kubernetes node pool.
Specifically, we wanted to downgrade the CPU from 2 OCPUs → 1 OCPU.

This document summarizes the key learnings and decisions taken during this process.

🔑 Key Points

Changing the CPU configuration of a node pool does not affect existing nodes immediately.

The new configuration only takes effect when new nodes are created.

Therefore, you must delete existing nodes for the change to apply.

⚙️ Procedure (Gradual Node Replacement)

Cordon and Drain a Node

Mark the node unschedulable so new pods won’t land on it.

Drain the node to safely evict running pods.

Approximate time: ~5 minutes.

Force Kill Remaining Pods (if necessary)

Some pods may not drain gracefully.

Force delete them if they block the process.

Delete the Node

Run kubectl delete node <node-name>

The node is removed from the cluster.

Automatic Node Recreation

The cluster auto-scaler / node pool mechanism will create a new node.

The new node comes up with the updated configuration (1 OCPU).

Pod Rescheduling

The Kubernetes scheduler automatically redistributes pods from the deleted node.

Pods are placed on available nodes with enough resources.

✅ Outcome

Gradual deletion of nodes ensures zero downtime.

Each new node created picks up the new CPU configuration.

After all nodes are replaced, the entire pool runs on 1 OCPU per node.

📖 Notes

Perform this gradually (one node at a time) to avoid capacity issues.

Monitor workloads during rescheduling to ensure no service impact.

Adjust node pool autoscaling settings if additional capacity is required.
