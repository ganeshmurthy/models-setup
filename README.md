# Models Setup

This repository contains a guide for setting up OSAC locally to use AI Grid
model management.

## Guide

- [Local OSAC setup for AI Grid model management](ai-grid-models-local-setup.md)

The guide covers building a local Kind installation, connecting an ACM hub and
its workload clusters, configuring the Git catalog used by Fulfillment and
Argo CD, and exercising model operations with the `osac` CLI.

Examples use placeholder values unless stated otherwise. Use your own cluster
names, hub URL, Git repository, and Quay namespace. Do not commit kubeconfigs,
access tokens, or other credentials.
