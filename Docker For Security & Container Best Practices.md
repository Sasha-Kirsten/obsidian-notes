
1) Why Container Security Matters
	Containers provide isolation, but they are not magic:
	- Containers share the host kernel
	- A Vulnerability in your image is a vulnerability in production
	- Misconfigured containers can expose the host
	- Running as root in a container is dangerous
	"Just because it is in a container does not mean it is secure. Defense in depth still applies."
	Two areas to focus on:
	1. Image Security: What goes INTO your image
	2. Runtime security: How containers are RUN
2) Running as NOn-Root
	By default, containers run as root. This is a security risk.
	