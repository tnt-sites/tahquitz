---
_schema: default
title: "Reviews"
description: "We come highly recommended with over 650 5-star reviews on Google."
pageSections:
  - _component: page-sections/heroes/interior-banner
    eyebrow: "Dental Patient Reviews in Palm Springs"
    heading: "5-Star Service Every Time"
    text: |-
      At Tahquitz Dental Group, we are proud to deliver exceptional care to all of our patients. We come highly recommended with over 650 5-star reviews on Google. If you’re looking for a reliable, skilled family dentist in Palm Springs, take a moment to read through our reviews and schedule an appointment!
    imageSource: "/src/assets/images/pages/reviews.webp"
    imageAlt: "Smiling Tahquitz Dental Group patient"
    buttonSections:
      - _component: building-blocks/core-elements/button
        text: "Read Our Google Reviews"
        link: "https://maps.app.goo.gl/kAiriM1AxgeoKwEa6"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
      - _component: building-blocks/core-elements/button
        text: "Read Our Facebook Reviews"
        link: "https://www.facebook.com/tahquitzdentalgroup/reviews"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
  - _component: page-sections/services/service-split
    anchorName: ""
    heading: "Leave Us a Review"
    subtext: |-
      Whether you’ve been visiting us for some time or you just came in to see us for the first time today, we would love to hear about your experience. We would appreciate you taking the time to leave us a Google review to let us know how we did so we can continue providing you with top-tier service.
    imageSource: "/src/assets/images/pages/reviews-2.webp"
    imageAlt: "Patient leaving a review on their phone"
    imageLeft: false
    compact: false
    background: tint
    buttonSections:
      - _component: building-blocks/core-elements/button
        text: "Leave Us a Google Review"
        link: "https://maps.app.goo.gl/kAiriM1AxgeoKwEa6"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
  - _component: page-sections/services/service-split
    anchorName: ""
    heading: "Share Feedback with the CEO"
    subtext: |-
      Would you like to submit feedback about your experience? You can do so directly with our CEO, Dr. Dev. By clicking on the link below, you will be able to email our CEO to tell them more about your experience with us!
    imageSource: "/src/assets/images/pages/reviews-3.webp"
    imageAlt: "Tahquitz Dental Group sign outside the Palm Springs office"
    imageLeft: true
    compact: false
    background: white
    buttonSections:
      - _component: building-blocks/core-elements/button
        text: "Share Feedback with the CEO"
        link: "#feedback-form"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
  - _component: page-sections/forms/appointment-form
    id: feedback-form
    heading: "Share Your Feedback"
    subtext: ""
    formAction: "https://tnt-adder.herokuapp.com/submit/78dc1827-7994-485c-9255-a0510dcc8663"
    formBlocks:
      - _component: building-blocks/forms/input
        label: "Name"
        name: "name"
        type: "text"
        placeholder: "Name"
        required: true
      - _component: building-blocks/forms/input
        label: "Email"
        name: "email"
        type: "email"
        placeholder: "Email"
        required: true
      - _component: building-blocks/forms/input
        label: "Phone"
        name: "phone"
        type: "tel"
        placeholder: "Phone"
        required: false
      - _component: building-blocks/forms/textarea
        label: "Your Feedback"
        name: "comments"
        placeholder: "Tell Dr. Dev about your experience."
        required: true
      - _component: building-blocks/forms/hidden
        name: "_subject"
        value: "feedback with the ceo"
      - _component: building-blocks/forms/submit
        text: "Send"
        borderRadius: "none"
        uppercase: true
  - _component: page-sections/ctas/more-to-explore
    heading: More to Explore
    buttonSections:
      - _component: building-blocks/core-elements/button
        text: "Request an Appointment"
        link: "/contact-us/request-an-appointment/"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
      - _component: building-blocks/core-elements/button
        text: "Meet the Dentists"
        link: "/meet-our-doctors/"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
      - _component: building-blocks/core-elements/button
        text: "Smile Gallery"
        link: "/smile-gallery/"
        variant: primary
        size: md
        borderRadius: none
        uppercase: true
---
