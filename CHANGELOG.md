# Changelog

All notable changes to gcp-resource-bucket are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Current state: a working Terraform module that provisions a public Google Cloud Storage
  bucket, uploads a local file as an object, grants `allUsers` read access, and outputs the
  object's download link. AgentGate PR guardrails are in place. No tagged releases yet.
