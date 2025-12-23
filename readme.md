📘 Bootstrap Revision Notes (Based on Your Code)
1️⃣ Bootstrap Setup (CDN)
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">


📝 Note

This link adds Bootstrap CSS to your project

CDN = no download needed

Always include it inside <head>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>


📝 Note

Required for navbar toggle, alerts, dropdowns

Must be placed before closing </body>

2️⃣ Navbar (Responsive)
<nav class="navbar navbar-expand-md bg-body-tertiary px-3">


📝 Note

navbar → Bootstrap navbar

navbar-expand-md → expands from medium screen

bg-body-tertiary → background color

px-3 → padding left & right

Brand Name
<a class="navbar-brand" href="#">Brand Name</a>


📝 Logo / Website name

Toggler Button (Mobile)
<button class="navbar-toggler" type="button" data-bs-toggle="collapse">
  <span class="navbar-toggler-icon"></span>
</button>


📝 Note

Appears on small screens

Used to open/close menu

Nav Links
<div class="collapse navbar-collapse" id="navbarNavAltMarkup">
  <a class="nav-link active" href="#">Home</a>
  <a class="nav-link" href="#">Contact</a>
  <a class="nav-link" href="#">About Us</a>
</div>


📝 collapse makes navbar responsive

3️⃣ Search Form (Flex)
<form class="d-flex">


📝 Note

d-flex → items in one line

form-control → styled input

btn btn-outline-success → outlined button

4️⃣ Card Component
<div class="card" style="width: 18rem;">


📝 Note

Used for product / blog / profile

Fixed width using rem

<img src="image.png">


📝 Image on top

<div class="card-body">


📝 Contains text and button

5️⃣ Buttons
<button class="btn btn-primary">Primary</button>
<button class="btn btn-success">Success</button>


📝 Note

btn → button base class

Colors: primary, secondary, success, danger

Anchor as Button
<a class="btn btn-primary" href="#">google</a>


📝 Links styled as buttons

Outline Button
<button class="btn btn-outline-info">Info</button>

6️⃣ Badges (Notifications)
<span class="badge text-bg-secondary">New</span>


📝 Note

Small count/label

Commonly used for notifications

<button class="btn btn-primary rounded-pill">
  messages <span class="badge text-bg-danger">4+</span>
</button>


📝 rounded-pill → capsule shape

7️⃣ Button Group
<div class="btn-group">


📝 Groups buttons in single row

8️⃣ Alerts (Dismissible)
<div class="alert alert-warning alert-dismissible fade show">


📝 Note

alert-warning → yellow alert

alert-dismissible → closable

fade show → smooth animation

9️⃣ Grid System
<div class="container">
  <div class="row">
    <div class="col bg-success">one</div>
    <div class="col bg-danger">two</div>
  </div>
</div>


📝 Note

container → center content

row → horizontal layout

col → equal width columns

✔ Responsive by default

🔟 Forms
Input Field
<input type="email" class="form-control">


📝 Note

form-control gives Bootstrap styling

Large Input
<input class="form-control form-control-lg">


📝 Bigger input size

Select Dropdown
<select class="form-select form-select-lg">


📝 Styled dropdown

1️⃣1️⃣ Checkbox & Switch
<input type="checkbox" class="form-check-input">


📝 Checkbox styling

<div class="form-check form-switch">


📝 Toggle switch version of checkbox

✅ FINAL REVISION SUMMARY

✔ You learned:

Bootstrap CDN

Navbar (responsive)

Cards

Buttons & badges

Alerts

Grid system

Forms

Checkboxes & switches

📌 Tip for Interview / Projects

You can say:

“I use Bootstrap to quickly build responsive UI using grid system, components like navbar, cards, forms, and utilities.”