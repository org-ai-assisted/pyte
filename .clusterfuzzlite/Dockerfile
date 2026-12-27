## Copyright (C) 2026 - 2026 ENCRYPTED SUPPORT LLC <adrelanos@whonix.org>
## See the file COPYING for copying conditions.

## AI-Assisted

## ClusterFuzzLite Python Dockerfile.
## https://google.github.io/clusterfuzzlite/build-integration/python-lang/

## Image: gcr.io/oss-fuzz-base/base-builder-python.
##
## Trust root - this image path is the canonical Python base for
## OSS-Fuzz / ClusterFuzzLite, published by Google's OSS-Fuzz
## project. The Dockerfile that produces this image lives in the
## OSS-Fuzz repo; the language-specific guide tells integrators to
## use this exact path:
##   https://github.com/google/oss-fuzz/tree/master/infra/base-images/base-builder-python
##   https://google.github.io/oss-fuzz/getting-started/new-project-guide/python-lang/
##
## Digest resolved from the 'ubuntu-24-04' tag via
## the registry manifest API (verification step, not trust source):
##   https://gcr.io/v2/oss-fuzz-base/base-builder-python/manifests/ubuntu-24-04
##   (docker-content-digest header)
##
## The ubuntu-24-04 tag matches the Ubuntu release of
## clusterfuzzlite-run-fuzzers:v1, so binaries built in the base-builder load
## in the run container. Move the tag only together with that image.
FROM gcr.io/oss-fuzz-base/base-builder-python:ubuntu-24-04@sha256:1acf413501a9ade1fcce38e141845912d816a63c5397a2fa50b279c211ef5151

## The shared CFLite smoke-run guard lives in org-ai-assisted/dist-ai (the single
## source for our cross-repo test/fuzz assets), NOT this package. Clone it at
## build time; build.sh sources $SRC/dist-ai/usr/share/clusterfuzzlite-lib/
## smoke-run.bash. dist-ai is public; @master per the org's branch-tracking model.
RUN git clone --depth 1 --branch master \
      https://github.com/org-ai-assisted/dist-ai "$SRC/dist-ai"

COPY . $SRC/pyte
COPY .clusterfuzzlite/build.sh $SRC/build.sh
WORKDIR $SRC/pyte
