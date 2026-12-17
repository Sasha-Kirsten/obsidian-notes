

1) Installing Docker
	We will use Docker Engine directly:
	## curl -fsSL https://get.docker.com | sh
	##Add yourself to docker group (avoids sudo)
	sudo usermod -aG docker $USER
	## Log out and back in for group change to take effect

	1) Verify Installation
		Command: docker version
		You should see Client and Server versions. If you only see Client, Docker daemon is not running.
		