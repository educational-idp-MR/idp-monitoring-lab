# 🚀 Stage 1: Lab Environment Setup

<div align="center">

[🏠 Home](./README.md) | [➡️ Next: Stage 2](./2-metricas-iniciales.md)

</div>

---

<!-- Timer Component -->
<link rel="stylesheet" href="../assets/css/timer.css">
<div id="stage-timer" data-stage-id="etapa1" data-stage-name="Stage 1: Environment Setup"></div>
<script src="../assets/js/stage-timer.js"></script>

---

> **ℹ️ Note:** Some screenshots contain annotations in Spanish. Their translation is included below each image.

## 📦 Signing In

> **Step 1:** Access Backstage

1. Go to the following URL: [backstage.eci-idp.click](https://backstage.eci-idp.click/)
2. Select the `Sign In` option and then use the username `student` and the password `student`.
![Backstage sign in](../resources/provisioning/register.png)

---


## ☁️ Creating the Base Application
1. Once in Backstage, go to the create section
2. On the card named `Java Spring boot app with prometheus and loki integration`, select the `choose` option

![Template selection](../resources/provisioning/selectCard1.png)

3. Follow the steps in the form. For the application name, use your institutional (Enlace) username as a prefix, replacing the `.` characters with `-`. For example, `juan-perez-p-app`.

Do not forget to add your GitHub username to the list of collaborators!

![Form: application name](../resources/provisioning/form1.png)

*Annotation: "No special characters (! \*.^&\_...), only letters, numbers and hyphens -".*

![Form: parent stack](../resources/provisioning/form2.png)

*Annotation: "Select your teacher's stack!"*

![Form: repository and collaborators](../resources/provisioning/form3.png)

*Annotations: "Do not change the organization! You will find your repository there" (Owner), "Give your repository a name (we recommend using the same name you gave the app)" (Repository), "Enter your GitHub username here! You will receive a collaborator notification" (GitHub Collaborators).*

4. Review the details you entered and press the `create` button

![Form: review](../resources/provisioning/form4.png)

*Annotation: "Check that everything is correct!"*

5. When the process finishes, you will receive the link to the GitHub repository where the application was created. To be able to write code in this repository, check the notifications of your GitHub account and accept the invitation to collaborate.

![Creation result](../resources/provisioning/form5.png)

*Annotations: "If you followed the steps, everything should be OK :)" and "Here you can find your new repository, with the base code!"*

![GitHub notification](../resources/provisioning/gitnotification.png)

*Annotation: "The collaborator invitation will arrive in your GitHub notifications :) Accept it."*

![GitHub invitation](../resources/provisioning/invitation.png)

*Annotation: "3. Accept the invitation".*

6. Once you accept the invitation, you can clone the repository and modify it as the lab instructs!

7. Meanwhile, the application will be deploying. You can find its status in `home` -> `your application name`. In the `ArgoCD overview` -> `Sync status / Health Status` section, wait until the application appears as `Synced` and `Healthy`. This can take between 3 and 5 minutes.

![Application in the catalog](../resources/provisioning/appstate.png)

*Annotation: "2. Select your app to see additional information".*

8. The following image explains the information that your application provides in Backstage
![Application page in Backstage](../resources/provisioning/apphome.png)

*Annotations: "Initial documentation of the app! (it also includes quick links to the lab)" (Docs), "Your repository!" (View Source), "Check that your app is Synced and Healthy" (ArgoCD overview), "Direct access to your app deployed on the web!" (Links).*

9. Go to the URL of your application to verify the deployment. Keep in mind that this is a simple application, so it does not have HTTPS certificates; for this reason you need to bypass the browser warning.

![Browser certificate warning](../resources/provisioning/skipcert.png)

*Annotation: "Give the browser permission to access your endpoint".*

10. At the end, you should see something like what is shown in the following image:
![Application endpoint](../resources/provisioning/apiendpoint.png)

---

## 🔧 Included Observability Configuration

The application you just deployed comes preconfigured with the integrations needed to expose metrics and logs. This configuration is in the `application.properties` file.

### Configured Properties:

![Spring Boot configuration](../resources/configuracion-java/configuracion-spring.png)

> **💡 Important note:** This configuration is already included in the template, so you do not need to modify it. However, it is important that you understand what it does, since it is the basis for all the monitoring you will implement in the following stages.

---

## ✅ Environment Verification

If you got this far and can see the application running in your browser, **congratulations!** You have successfully completed the environment setup.

### In this stage you created:

1. A GitHub repository with a Java application configured to expose metrics and logs.
2. The configuration needed to integrate the application with your teacher's observability stack.
3. A deployment of the application in Kubernetes.

> **💡 Tip:** Save the DNS of your application; you will need it throughout the lab.

**Record in your logbook (you can find it at the path /docs/Bitacora.md of your repository):**
- ✍️ Application DNS
- 📸 Screenshot of the application running
- 📝 Any problem you encountered and how you solved it

---

## 📍 Next Steps

Now that your environment is configured, it is time to explore the metrics exposed by the application.

---

<div class="finish-stage-container">
  <button id="finish-stage-btn" class="finish-stage-btn" data-next-url="./2-metricas-iniciales">
    ✅ Finish Stage and Continue ➡️
  </button>
  <p class="finish-stage-info">
    💾 When you click, your time will be saved automatically and you will continue to the next stage
  </p>
</div>

---
