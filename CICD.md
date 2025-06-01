# CI/CD

In today's fast-paced digital world, users expect software updates to be fast, reliable, and bug-free. Gone are the days when development teams could afford long release cycles and manual deployment processes. This is where CI/CD – Continuous Integration and Continuous Delivery/Deployment – steps in.

CI/CD isn't just a buzzword. It's a modern development practice that allows teams to build, test, and release software at lightning speed while maintaining quality and stability. By automating every step from code commit to deployment, CI/CD transforms the way software is delivered – enabling developers to move faster, catch bugs earlier, and deliver value to users continuously.

Whether you're launching a startup or maintaining enterprise-scale applications, understanding and implementing CI/CD is essential for staying competitive in today's software-driven world.

## Difference between Delivery and Deployment

* Continuous Integration: Automatically builds and tests code every time developers push changes to a shared repository.

* Continuous Delivery: Automatically prepares and stages code changes for release to production after passing tests.
* Continuous Deployment: Takes Continuous Delivery a step further by deploying every successful change directly to production automatically.

## Stages of the CI/CD pipeline

![Image of CI/CD Pipeline](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*WBRCowph3GrOW_-0oiR9RQ.jpeg)

### Continuous Integration (CI)

Continuous Integration is the first stage of the CI/CD pipeline. It involves automatically building and testing code changes as they are committed to the repository. This stage ensures that the changes made by developers do not break the existing codebase. It helps to catch errors early in the development process, making it easier and less expensive to fix them. CI also helps ensure the code is always ready for release and is kept in a deployable state, ready for the next stage.
### Continuous Testing

Continuous Testing is the next stage of the pipeline, where automated testing takes place. Once the code is built in the CI stage, automated tests are triggered, which checks if the code works as expected. It ensures that your application meets all the functionality and quality assurance requirements and eliminates the need for manual testing. This stage also allows you to test your application in different environments and configurations.
### Continuous Delivery (CD)

Continuous Delivery is the third stage of the pipeline. This stage involves preparing the code for release to production. The code is deployed to staging environments, where it undergoes acceptance tests, and feedback is provided to the developers. The goal is to make sure the code is ready for deployment and meets the necessary quality standards.
### Continuous Deployment (CD)

Continuous Deployment is the last stage of the pipeline. It involves the automatic release of code changes to the production environment. With continuous deployment, there is no need for manual intervention, this eliminates the possibility of human error. This stage ensures that your code is deployed in a timely and efficient manner, enabling release cycles to be shortened.
### Continuous Monitoring

Once the code is deployed, it is essential to monitor your applications continuously. Continuous Monitoring is about gathering metrics, logs, and other data from your deployed application, analyzing it, and providing feedback to the development team on application performance. This feedback is valuable in identifying defects and making improvements to the application’s functionality.

## Benefits of CI/CD

* Faster feedback loop for developers
* Higher code quality through automated testing
* Reduced manual errors in deployment
* Rapid and reliable releases

## Setting up a simple CI/CD

First go to your GitHub directory you want to have a CI/CD pipeline.

![afbeelding](https://github.com/user-attachments/assets/80500ad7-0a26-4fec-adeb-6e6cdf50bdcb)

This is where i have added mine. Disregard the .github/workflows folder as that was created by aading this pipeline. From here on the top go to "Actions" tab.

![afbeelding](https://github.com/user-attachments/assets/1eb634bd-11c6-4a27-aa5c-cb0590b60e18)

This is what you will see. Click on "set up a workflow yourself" to begin.

![afbeelding](https://github.com/user-attachments/assets/cc7a43ea-0311-4279-b358-92a3b33603fd)

Now we can set up our YAML configuration for our workflow. I added the following:

```bash
name: Build and publish Docker image

on:
  push:
    branches: ['main'] 

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@v5
        with:
          context: .  
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v2
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true


```

Now in the top right you can commit your changes to create this file. Afterward go back to the "Actions" tab to go and check on your brand new workflow.

![afbeelding](https://github.com/user-attachments/assets/8fedbfe7-0370-4e73-987f-92a654032f7b)

If you can see a green check this means your new workflow is set up correctly. You can see with mine that there are various red error symbols, this was because i made some initial errors when setting up the file but is nothing to worry about.

Now everything should be set up. Have fun with your new workflow.