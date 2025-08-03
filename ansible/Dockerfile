FROM ubuntu:20.04
RUN apt update && \
    DEBIAN_FRONTEND=noninteractive apt install -y ansible sshpass openssh-client && \
    apt clean
CMD ["/bin/bash"]
