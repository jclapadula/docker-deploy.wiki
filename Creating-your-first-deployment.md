Creating your first deployment in Docker Deploy is very easy!

What you have to do is:
1. Go to https://dockerdeploy.cloud/dashboard and Register
2. When logged in in the dashboard, click **+ Create**  
<img src="https://github.com/jclapadula/docker-deploy/assets/5720713/7a805c8b-a0b9-4d04-9bce-d9ec8c963133" width="250">

3. In the next screen chose:
    - A name for your deployment
    - An URL for your deployment. If you start it with **https**, Docker Deploy will generate the certificates for you.
    - A size for the deployment. You can keep the smallest one for testing ;)
    - A Docker Compose file. You can chose one from the [templates](https://github.com/jclapadula/docker-deploy/tree/main/templates) and copy-paste it into the text area.

4. Save your deployment
5. Hit **Deploy**
6. For the chosen URL to work, you need to create an A DNS record in the domain, pointing to the IP that is assigned to your deployment.
![First deployment with URL and IP](https://github.com/jclapadula/docker-deploy/assets/5720713/3f1751f3-6c4a-42c4-9def-6aba5bec3c56)

🚀 Thats it! The services you deployed should be working by now