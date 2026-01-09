**Docker Setup (January 6th, 2026)**

Steps and tips for setting up Docker:
* To setup Docker, I followed the instructions that were in the lecture. Make sure to navigate to the correct [link](https://hub.docker.com/r/risserlin/bcb420-base-image) for the Docker image, and to select the correct tag before pulling it on to the local machine.
* Since I have a M-chip MacBook, I pulled the arm64 image on to the desired directory on my local computer ('cd' your way through until you reach the folder you want - I created a specific BCB420 folder)
* After the image was successfully pulled, I could then start it up and login to RStudio through there (remember: the username is just 'rstudio'!)
* Now logged in, make sure to change the working directory to the 'projects' folder in RStudio to make sure anything that is created or written is also on the local computer!


**Creating an container/image + basic R notebook (January 8th, 2026)**

Building a Docker image:
* I followed [this tutorial](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/) to create my container and install the additional packages. I used `docker init` to generate the initial Dockerfile and then edited as accordingly below:
`FROM risserlin/bcb420-base-image:winter2026-arm64 AS final

RUN R -q -e "install.packages('BiocManager'); \
             BiocManager::install(c('DESeq2', 'enrichplot'), ask = FALSE, update = FALSE); \
             install.packages('pheatmap')"`
* The Dockerfile is placed in this repo
* Then I built the image by running: `docker compose up --build`, which then showed up on the Docker app
* Then ran the image to build a container by modifying the code from lecture: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 bcb420-app`
* Done!

Basic R Notebook:
* I launched the container and was able to begin editing in RStudio
* I first ran `git clone` so that I could later push my notebooks on to this repo!
* Then I wrote my notebook that calculates the fold change of each gene of randomly generated integers (in notebooks/basic.Rmd)