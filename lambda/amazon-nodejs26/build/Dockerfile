# Use Amazon Linux for our deployment/build images
# New image tags are released every two years..2023, 2025, 2027, etc
FROM public.ecr.aws/amazonlinux/amazonlinux:2023

# Add correct node version to dnf repo list
# See https://github.com/nodesource/distributions for supported versions (use rpm)
# Download to a file rather than piping into bash: a pipe's exit status is bash's, so a failed download
# would succeed and be cached, and every rebuild would reuse that broken layer.
RUN curl -fsSL https://rpm.nodesource.com/setup_26.x -o /tmp/nodesource_setup.sh \
    && bash /tmp/nodesource_setup.sh \
    && rm /tmp/nodesource_setup.sh

# jq and findutils (xargs) are used in the assume_aws_role.sh copied
# into the build below
# python3.12 is for the SAM CLI below
RUN dnf install -y unzip python3.12 python3.12-pip nodejs jq findutils gzip tar git make gcc-c++ \
    && dnf clean all

# If the NodeSource repo doesn't end up supplying nodejs, dnf quietly installs Amazon Linux's own
# package instead. Fail here, before anything that depends on the Node version is installed, so the
# build stops on a wrong-Node error rather than a confusing yarn or osls failure.
RUN node -e "if (!process.versions.node.startsWith('26.')) { console.error('Expected Node 26, found ' + process.version); process.exit(1) }"

RUN npm install -g yarn@1 \
    # Use the osls fork instead of the upstream Serverless Framework due to Serverless Framework v4 issues
    # Node 26 needs osls v4: osls v3 runs on AWS SDK v2, which stalls reading any response that arrives
    # in more than one chunk under Node 26's read() behaviour. 4.10.0 is the first release that supports nodejs26.x.
    # For function URLs with authorizer NONE, osls grants lambda:InvokeFunction alongside lambda:InvokeFunctionUrl
    && yarn global add osls@4.10.0

# Install AWS CLI based on architecture selected
ARG TARGETARCH
RUN if [ "$TARGETARCH" = "amd64" ]; then \
        curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"; \
    else \
        curl "https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip" -o "awscliv2.zip"; \
    fi \
    && unzip awscliv2.zip \
    && ./aws/install \
    && rm -rf awscliv2.zip aws

# Install AWS SAM CLI. Current releases need Python 3.10+, and on Amazon Linux 2023's default
# python3 (3.9) pip silently falls back to an old release that predates the nodejs26.x runtime.
# Pinned to a release verified to support nodejs26.x, so a rebuild can't quietly pick up a
# different, possibly older, release.
RUN python3.12 -m pip install --no-cache-dir aws-sam-cli==1.174.1

# Move our assume role script to folder in the shell's $PATH
COPY --chmod=755 assume_aws_role.sh /usr/local/bin/assume_aws_role

# Create a blank working directory for the app / build to default to running in
WORKDIR /app

# Verify node installation as default command - use the docker run cmd arg to specify
# your actual command to run when using this image
CMD ["node", "--version"]
