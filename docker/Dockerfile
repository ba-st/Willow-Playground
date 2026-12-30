# Stage 1: Load the project
FROM ghcr.io/ba-st/pharo-loader:v14.0.1 AS loader

COPY --chown=pharo:users ./source ./source
COPY --chown=pharo:users ./.git/ ./.git/
RUN pharo metacello install gitlocal://./source \
  WillowPlayground --groups Deployment

# Stage 2: Copy the Pharo image into the base
FROM ghcr.io/ba-st/launchpad:v9

COPY --from=loader /opt/pharo/Pharo.image ./
CMD [ "launchpad-start", "playground" ]
