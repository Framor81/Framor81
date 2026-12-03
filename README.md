### Hi, I'm Francisco 👋

I'm a software engineer in Austin. I studied Computer Science and Math at Pomona College ('26), and most of what I build starts with a real person who needs it, whether that's a student trying to get to the airport or someone who can only control a robot with their eyes.

Long term, I want to build assistive robots for people with limited mobility. Day to day, I build agent harnesses that connect Claude models to tools through MCP, and on the side I'm setting up a small Slurm and Kubernetes cluster to learn how compute clusters actually get scheduled, monitored, and fixed when they break.

---

#### Things I've built

🚐 **[P-ickup](https://github.com/aspc/pickup)** · [p-ickup.com](https://p-ickup.com/)
My cofounder and I built this to replace the Google Sheet Pomona used to group students into shared airport rides. It became the matching system 900+ students used, with a Python matching engine and an admin dashboard the operations team used every day. I was on call during travel rushes, and Pomona's student government ended up buying it.

👁️ **[Eyes in Motion](https://github.com/Framor81/2024-SURP--Eyes-In-Motion-)** · [poster](https://franciscomoralespuente.com/publications/EyesInMotionPoster.pdf)
Driving a robot with just your eyes. I wrote the gaze control in Python and OpenCV and sent commands to the robot over TCP. It took 3rd place at the ACM Student Research Competition at Tapia 2025, and my senior project rebuilt the tracker with MediaPipe and a custom CNN so it held up in changing light ([paper](https://franciscomoralespuente.com/publications/EyesInContinuedMotion_CSSeniorThesis.pdf)).

🛤️ **[BoxSim](https://github.com/Framor81/BoxSim)** *(still in progress)*
A tool for drawing paths along the ground in Unreal Engine 5, to scale and placed exactly where you want them, so a simulated robot can learn to follow them. It records labeled camera frames along the path and trains a small model to steer.

🔧 **[UnrealCV pull request](https://github.com/unrealcv/unrealcv/pull/328)**
My first merged open-source contribution: C++ commands for changing an object's materials, which my lab needed for randomizing simulated scenes.

📐 **[Network Flows in Reinforcement Learning](https://franciscomoralespuente.com/publications/NetworkFlowsRL_MathThesis.pdf)**
My math thesis, on using linear programming and shadow prices to shape how a reinforcement learning agent is rewarded.

---

**Usually working in** Python, TypeScript, C++, Java, SQL, and Bash on Linux, with Grafana and Prometheus for watching things run.

More about me on my [website](https://franciscomoralespuente.com) or [LinkedIn](https://www.linkedin.com/in/francisco-morales-puente-a93479259/).
