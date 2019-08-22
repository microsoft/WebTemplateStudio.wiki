There are 5 categories of disabilities:
1) Visual *
2) Motor: Make interactive elements (ex. buttons, inputs) have a sufficiently big margin of error (ex. bigger buttons)
3) Mental
4) Speech: Mostly a consideration for projects that require voice recognition/processing (ex. Alexa, Siri)
5) Hearing: For projects where completing the user journey provides auditory cues
*we will focus on accessibility for Visual since it's the most applicable
To check a11y compliance:
    - go to https://accessibilityinsights.io/ and add to chrome 
    - click on the chrome extension and select assessment on any website 
    - go through the 24 tests and make sure it all passes
Additional notes: 
Visual impairments
    - color contrast in all modes (explained in bottom section)
    - increase text size to 200% and make sure nothing overlaps or covers the text
    - add aria-labels for buttons and inputs, hide the aria labels for decorative svgs
    - make sure all focusable elements (ex. buttons, inputs) are tabbable and both space and enter key register onclick events
    - go through the extension with the screen reader and make sure the flow is intuitive to visually impaired users 


