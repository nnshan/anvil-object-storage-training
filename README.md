# Powering Data-Intensive AI Workflows with Anvil Object Storage

Hands-on notebook for the Anvil Object Storage training (Rosen Center for Advanced Computing, Purdue University).

## What's inside

`anvil_object_storage_training.ipynb` follows the training slides:

0. Set up your own conda environment (in `$PROJECT/$USER/conda_envs`) and Jupyter kernel
1. Introduction to object storage
2. Access, rclone and s3cmd, your first bucket, and the public `ai-datasets` bucket
3. Moving data from scratch and project into a bucket
4. ML/AI workflows
   - Example 1: evaluate a detector on COCO, read from the bucket
   - Example 2: train on fast.ai Imagenette, streamed from a packed archive
   - Example 3: your own dataset: pack it into shards, upload it, train from your bucket
5. Sharing, best practices, troubleshooting, cleanup

No object storage access yet? Set `HAS_ACCESS = False` in Section 2. Everything that reads Anvil's
public `ai-datasets` bucket still runs.

## Get started

1. Open the [Anvil Notebook Service](https://notebook.anvilcloud.rcac.purdue.edu), select Anvil GPU Notebook, and request 1 core/4GB RAM with GPU (4GB).
2. Open a terminal and clone this repository:
   ```bash
   git clone https://github.com/nnshan/anvil-object-storage-training.git
   ```
3. Open `anvil_object_storage_training.ipynb` with the default **Python 3** kernel and run Section 0 once.
4. Switch to the **Python (Anvil S3 Training)** kernel and work through the sections.

To get the latest version later: `cd anvil-object-storage-training && git pull`

## Help

- [Anvil Object Storage guide](https://docs.rcac.purdue.edu/userguides/anvil/objectstorage/)
- [RCAC dataset catalog](https://docs.rcac.purdue.edu/datasets/)
- Open a ticket: [ACCESS](https://support.access-ci.org/help-ticket) · [NAIRR](https://nairrpilot.org/open-support-request)· [Anvil Support Hour](https://purdue.ca1.qualtrics.com/jfe/form/SV_0c7EMtiyOWjuG0K)
