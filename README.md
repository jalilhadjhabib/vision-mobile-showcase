# Vision Mobile

Vision Mobile gives users of Biteye Group's Vision Workspace a responsive web interface for handling requests across desktop and mobile.

[Open the landing page](https://vision-group-mobile.com/landing) · [Biteye product overview](https://biteye-group.com/)

## What it does

- Review and respond to requests associated with Vision Workspace.
- Receive notifications about request activity.
- Access user and client management workflows from a responsive interface.

## The landing page

A public page presents the app on a real-time 3D phone. Visitors can grab a request and swipe it right to approve or left to refuse, then follow the phone through the request types and dark mode, and see the same workspace on a laptop.

<p align="center"><img src="assets/screens/vision-landing-hero-desktop.webp" width="88%" alt="Landing page with a 3D phone and requests floating around it"></p>
<p align="center"><img src="assets/screens/vision-landing-swipe-desktop.webp" width="88%" alt="Swiping a request to approve or refuse it"></p>
<p align="center"><img src="assets/screens/vision-landing-requests-types-desktop.webp" width="88%" alt="The request types stacked above the phone"></p>
<p align="center"><img src="assets/screens/vision-landing-dark-mode-desktop.webp" width="88%" alt="Day and night display"></p>
<p align="center">
  <img src="assets/screens/vision-landing-hero-mobile.webp" width="30%" alt="Landing page on a phone">
  <img src="assets/screens/vision-landing-swipe-mobile.webp" width="30%" alt="Swiping a request on a phone">
  <img src="assets/screens/vision-landing-dark-mode-mobile.webp" width="30%" alt="Dark mode on a phone">
</p>

## The app

<p align="center"><img src="assets/screens/vision-dashboard-desktop.webp" width="88%" alt="Dashboard on desktop"></p>
<p align="center"><img src="assets/screens/vision-requests-desktop.webp" width="88%" alt="Pending requests on desktop"></p>
<p align="center"><img src="assets/screens/vision-accept-desktop.webp" width="88%" alt="Accepting a request with a note"></p>
<p align="center">
  <img src="assets/screens/vision-login-mobile.webp" width="30%" alt="Sign-in page on mobile">
  <img src="assets/screens/vision-dashboard-mobile.webp" width="30%" alt="Dashboard on mobile">
  <img src="assets/screens/vision-requests-mobile.webp" width="30%" alt="Pending requests on mobile">
</p>
<p align="center">
  <img src="assets/screens/vision-accept-mobile.webp" width="30%" alt="Accepting a request on mobile">
  <img src="assets/screens/vision-accepted-mobile.webp" width="30%" alt="Accepted request on mobile">
  <img src="assets/screens/vision-dashboard-dark-mobile.webp" width="30%" alt="Dashboard in dark mode">
</p>

<sub>Screenshots were taken from a local run with fictional demo data (invented company, clients, requests and users). The interface is in French.</sub>

## Architecture

A responsive web frontend connects to an application backend for request workflows and data access. An API integration exchanges information with Vision Workspace. The landing page is built with three.js and GSAP, and respects the visitor's reduced-motion setting.

## My role

As a full-stack developer at Biteye Group, I was responsible for design, implementation and coordination for Vision Mobile.
