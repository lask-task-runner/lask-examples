# The recipe form of an environment: an image built from this file
# rather than pulled by name. `lask sync` is what materializes it.
FROM alpine:3.22.2

# The build is given only the files the recipe's `inputs` name, which is
# why main.lask lists this one.
COPY packages.txt /etc/packages.txt
RUN apk add --no-cache $(cat /etc/packages.txt)
