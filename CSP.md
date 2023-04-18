# CSP and framework

## notes on csp and framework
[csp reading](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

- a container abstraction allows someone to launch a virtual version of a system like a computer and allow them to use the computer almost exactly like you'd want to use your own for whatever purpose.
- a function extraction allows users to run a single script of code without needing an entire OS or virtual instance.
- bare metal abstraction gives people access to amazon hardware for low level functions.
- a full container abstraction lets users perform basic functions without them having the responsibility of micromanaging every little setting and feature to keep their instance secure.
- a control plane defines, deploys and lifecycles containers by exposing API
- data planes provide capacity like RAM and storage so that instances can run on a network and connect to a network.
- Lambda is an example of a function abstraction. The special thing about lambda is that it is an event-driven model. this means you can trigger lambda event in another aws service

## things I want to know more about
no further questions. 