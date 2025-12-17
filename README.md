# Helm in Practice - Designing, Deploying, and Operating Kubernetes Applications at Scale

This repository contains the code snippets and images used in the book *Helm in Practice - Designing, Deploying, and Operating Kubernetes Applications at Scale*.

## Who This Guide is For

"Helm in Practice" is designed for anyone eager to harness the power of clean, efficient, and scalable application deployment on Kubernetes using Helm.

Since it covers different topics in a progressive manner, it's suitable for beginners, intermediate users, and advanced practitioners alike. Here's a more detailed take on who will benefit from this guide, in no particular order:

- **Software Developers**: If you're a developer tired of the manual toil of deploying applications to Kubernetes, this guide will teach you how to package your applications as Helm charts, manage dependencies, and automate deployments.

- **DevOps Practitioners, SREs and SysAdmins**: For those managing Kubernetes clusters and application deployments, this guide will provide you with the skills to provide repeatable, reliable, automated, and secure deployments using Helm. Discover where and how Helm fits into your CI/CD pipelines and GitOps workflows. Increase your operational excellence and productivity by mastering Helm.

- **Architects and Technical Leads**: If you're responsible for designing systems and workflows, this guide will help you understand how to structure Helm charts for complex applications, manage releases, and ensure consistency across environments.

- **Project Managers and Team Leads**: Understanding the technical aspects of the modern software delivery process is crucial for effective project management. This guide will help you see how Helm fits into the broader DevOps and GitOps landscape. A basic-to-intermediate understanding of Kubernetes concepts is recommended to get the most out of this guide.

- **Students and Tech Enthusiasts**: If you're learning about Kubernetes and cloud-native technologies, this guide will provide you with practical knowledge and hands-on experience with Helm, a key tool in the Kubernetes ecosystem.

No matter your role, Helm is a tool that unites teams, processes, and tools and aligns different efforts towards a common goal: delivering reliable, scalable, secure and efficient platforms and applications on Kubernetes. This guide will help you master the techniques and strategies needed to achieve this goal.

## What You Will Learn

This guide sets out to explain Helm in context, not in isolation. It looks at the library, the ecosystem around it, and the ideas that hold everything together. This guide is designed to take you from a solid understanding of the fundamentals to confidently operating, debugging, and designing Helm-based systems in real production environments.

By the end of this guide:

- You will understand **what Helm really does**, how it models state, tracks releases, and translates declarative intent into concrete Kubernetes resources. You will know exactly what happens during install, upgrade, rollback, and uninstall operations, and why Helm behaves the way it does in each phase.

- You will learn how to **install, configure, and operate Helm correctly**, including how Helm uses environment variables, configuration paths, caches, registries, plugins, and Kubernetes authentication. You will be able to reason about Helm's behavior across machines, users, CI systems, and clusters.

- You will master **chart structure and chart design**, from simple charts to complex, production-grade charts with dependencies, subcharts, CRDs, hooks, and lifecycle ordering. You will understand how charts are rendered, validated, versioned, packaged, and distributed.

- You will learn how to **customize deployments safely and predictably**, using values files, schemas, overrides, and defaults. You will understand how configuration is merged, validated, and exposed to templates, and how to design charts that are flexible without becoming fragile.

- You will gain a deep understanding of **Helm releases and revision history**, including how upgrades, rollbacks, and uninstall operations are recorded and replayed. You will know how to inspect what Helm installed, what it intended to install, and how that differs from what is currently running in the cluster.

- You will learn how to **debug Helm effectively**, using dry runs, debug output, rendered manifests, hooks inspection, and release metadata. You will be able to diagnose failed installs, partial upgrades, broken hooks, and ordering issues without guessing.

- You will understand **advanced Helm behaviors** such as dependency resolution, CRD handling, hook execution order, lifecycle guarantees, and the subtle differences between Helm's desired state and Kubernetes' actual state.

- You will build and deploy **real multi-service applications with Helm**, managing dependencies, secrets, configuration, services, and databases in a repeatable and testable way. You will see how Helm fits into realistic application workflows, not just toy examples.

- You will learn how to **secure and verify Helm charts**, including provenance, signing, verification, and distribution through both traditional repositories and OCI registries.

- Finally, you will understand **how Helm fits into GitOps workflows**, how it interacts with tools like Argo CD, where responsibilities overlap, and where they must be kept separate. You will learn how to use Helm effectively in declarative delivery systems without fighting the tool or the platform.

This guide focuses on **how Helm behaves in practice**, not just how to run commands. The goal is not memorization, but confidence: knowing what Helm is doing, why it is doing it, and how to design systems that work with it instead of around it.

By the end of "Helm in Practice", my goal is for you to feel comfortable with Helm, transforming your perception of the ecosystem from a labyrinth of complexity into a well-organized, manageable, and actionable path.

## About the Author

[Aymen El Amri](https://aymenelamri.com) is a software and cloud-native engineer, trainer, author, and technopreneur with 15+ years of experience in building and scaling distributed systems, cloud architectures, and modern software delivery pipelines.

He founded [FAUN.dev()](https://faun.dev/join), one of the web's most active developer communities focused on Kubernetes, cloud-native engineering, modern software delivery, and other related topics.

He has trained thousands of engineers on DevOps, SRE, Kubernetes, microservices, and cloud architectures, helping teams build reliable and scalable systems. His technical guides and courses are widely used by engineers and organizations looking to adopt cloud-native practices.

His work earned several honors, including a national open-source award. He also advises companies on shaping their cloud-native and platform engineering direction. TechBeacon listed him among the top 100 DevOps professionals to follow.

Find him on [X](https://twitter.com/eon01), [LinkedIn](https://www.linkedin.com/in/elamriaymen/) and [FAUN.dev()](https://faun.dev/@eon01).

## Join the Community

This guide was published by FAUN.dev(), an online platform and community dedicated to helping software engineers and developers keep up with what matters in a fast-evolving landscape. Join us by subscribing to our newsletter at [faun.dev/join](https://faun.dev/join). Every week, we share the most important and relevant articles, tutorials, and videos on the latest technologies and trends, including cloud-native, DevOps, Kubernetes, microservices, and more.

You can also follow us on X at [@joinFAUN](https://x.com/joinFAUN) and [LinkedIn](https://www.linkedin.com/company/22322295) to stay up to date with the latest news and announcements, including free and premium guides, articles, and tutorials.
