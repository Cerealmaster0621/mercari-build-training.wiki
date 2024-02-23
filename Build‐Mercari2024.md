# Step 5

## Docker
![td-vd-cd](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*Pl6LBBBtTogT1pO2_xx1qw.png)
### Why use Docker?
Docker uses a Container Deployment technology that is one step more developed from Virtualized deployment. Until `Step 4`, we used our **local environment** for developing. This local environment(computer) contains our OS, source code, dependencies and db etc... in hardware so there is no problem when we're only developing in single hardware unless our computer is physically broken. However, imagine we work with other people, or we want to develop our application with several computers. There is no way that we can coop with these people with only single machine. One way to solving this problem is actually using Virtual Machines such as VMware. Virtual Machines are basically making virtual computer using our **actual hardware resources**. This used to be a good approach, but the problem is that we have to make everything from Hardware level to user-mode. So when 100 people wants to work with our application, we have to make 100 Kernel, Virtual Hardwares(such as NIC), OS etc... this gets too big. Docker started from this idea what we actually need and what we don't when we code. It will only capture the **Image** of the application that is highly related to our development, such as `Go` or `Python` in our case, which version we use, dependencies, and other databases that we have to treat with.

![Image-container](https://miro.medium.com/v2/resize:fit:662/format:webp/1*rCo_Q1-f7V5zYoKAQed_Mw.png)

### Image and Container
**Image** and **Container** in Docker work together to unbind Docker technology. However, there are some differences between Image and Container. The major difference is that Image stands on higher hierarchy than Container, that multiple Container can be existed inside one Image.

### Volume
![docker volume-container](https://miro.medium.com/v2/resize:fit:1200/1*xONk464vW-xNYxzE_HsSkw.png)


# Step 6 - CI/CD

## GitHub Action

