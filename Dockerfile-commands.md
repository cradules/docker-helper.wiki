The following list is a similar one, but this time, we are covering the commands you can use in a Dockerfile, and we've arranged it in an order similar to the one you would use when working within the Dockerfile:

* FROM <image_name>[:<tag>]: Base the current image on <image_name>
* LABEL <key>=<value> [<key>=value>...]: Add metadata to the image
* EXPOSE <port>: Indicate which port should be mapped into the container
* WORKDIR <path>: Set the current directory for the following commands
* RUN <command> [ && <command>... ]: Execute one or more shell commands
* ENV <name>=<value>: Set an environment variable to a specific value
* VOLUME <path>: Indicates that the <path> should be externally mounted volume
* COPY <src> <dest>: Copy a local file, a group of files, or a folder into the container
* ADD <src> <dest>: The same as COPY but can handle URIs and local archives
* USER <user | uid>: Set the runtime context to <user> or <uid> for commands after this one
* CMD ["<path>", "<arg1>", ...]: Define the command to run when the container is started