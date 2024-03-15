# Installation

1. Navigate to "Code" dropdown menu and click on HTTPS tab under "Local"
2. Open your computer's Terminal
3. Adjust your working directory to be the location where you want this directory to be cloned
```
mkdir BookPins
cd BookPins
```
4. Type `git clone` and paste the URL copied from the HTTPS tab. Hit enter and you should have a local clone of this repository.

# Deployment

1. Open the repository in your IDE of choice.
2. Open a Terminal window and navigate to the `backend` folder: `cd backend`
3. Install the following by using `npm install`:
```
npm install express
npm install nodemon
npm install mongoose
```
4. Open another Terminal window and navigate to the `frontend` folder: `cd frontend`
5. Run `npm i` to install all dependencies
6. Open a third Terminal window (It should be outside frontend/backend directories)
7. Run `./run_proj.sh`
8. This should take you to a window with our application running
