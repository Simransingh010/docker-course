# set the base image to create an image  for react app
FROM node:24-alpine

# create a new user with permissions to run the app
# -S creates system user
# -G -> add the user to the group
# this is done  to avoid running the app as root user
# if the app is run as root,  any vulnerability in the app can be exploited to gain root access to the host machine
# it is a good practice to run the app as a non-root user

RUN addgroup app && adduser -S -G app app

# set the user  to run the app
USER app

# set the working directory
WORKDIR /app


# copy the package.json and package-lock.json files to the working directory
# this is done before copying the rest of the files  to take advantage of Docker's caching mechanism
#if the package.json and package-lock.json files has not changed, Docker will use the cached layer and will not run npm install again

COPY package*.json ./


#sometimes the ownership of the files can be changed when copying the files to root
# and thus the app cant access the files and throws an error like EACCES: permission denied
# to avoid this, change the ownership of the files to the app user

USER root


#change the ownership of the files to the app directory to the app user
# chown -R <user>: <group><directory>
#chown command changes the user and/or group ownership of a file or directory
RUN chown -R app:app .

# change the user back to  app user
USER app
 

#install dependencies
RUN npm install




#copy the rest of the files to the working directory 
COPY . .

#expose the port 5137 to tell docker that the container listens on the specified network port at runtime

EXPOSE 5137

#command to run the app
CMD npm run dev
