# Member Dashboard

*   **Appointment**: This will show the availability set in the Calendly calendar
*   **Events:** Eventbrite events will be displayed here
*   **Wardrobe and Contract**: PDFs that are customized for each member. This can be uploaded on the admin panel
*   **Payment:** The invoice created on Stripe

# Admin Guide

## Managing applications

Navigate to the`/admin/applications` page to manage applications, you will see a list of all pending member applications. Each application is displayed with the applicant's first name, last name, and email address.

To approve an application, click the "Approve" button. This will create a new Stripe customer for the applicant and will send them an email asking them to set a password for their account. This welcome email can be resent if the user requests for it.

## Manage member information

The`/admin/members` page lists all members, select a specific member to manage their information. Admins can upload the member's wardrobe PDF or contract by clicking the "Choose File" button and selecting the appropriate file. They can also send a reset password email to the member if needed. Admins can also remove Wardrobe PDFs and Contract PDFs that are uploaded using the red "Remove" button. Users can also be deleted using the red "Delete User" button at any time.

## Creating an invoice

All approved members will have corresponding emails created on the stripe dashboard. To create an invoice, navigate to [your Stripe Dashboard](https://dashboard.stripe.com/customers), select the customer you want to invoice, and then click "Create Invoice". This invoice will then show up in the member's dashboard when they click the "Payment" section.

## Managing Learn More Page Content

The "Learn More" page content can be managed through the`/admin/learn-more` route. This page allows you to add, edit, and delete content sections dynamically.

### Legend for Section Names

*   hero: The hero section at the top of the page.
*   brand: The "Our Brand" section.
*   membership: The "Our Membership" section.

### Steps to Manage Content

1. View Existing Content: The page displays a list of all existing content sections.

2. Add New Content: Fill out the form with the section name, title, content and then click "Submit".

3. Edit Existing Content: Click the "Edit" button next to the content you want to edit, update the form fields, and click "Submit".

4. Delete Content: Click the "Delete" button next to the content you want to remove.

## Managing Member Page Carousel Content

The carousel content on the member page can be managed through the`/admin/member-carousel` route. This page allows you to add, edit, and delete slider items dynamically.

### Steps to Manage Slider Content

1. View Existing Slides: The page displays a list of all existing slides.

2. Add New Slide: Fill out the form with the title, description, and background color, then click "Submit".