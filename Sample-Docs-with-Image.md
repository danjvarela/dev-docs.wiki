`click-to-copy`

The click-to-copy custom attribute allows users to copy texts, contact details or any other data with a single click on a trigger element. It shows a tooltip when the user hovers to provide the information that the data can be copied by clicking it.

### Features

1. **One Click Copy**: Easily copies any data or details by simply clicking the desired element.
2. **Easy Integration**: Easily attaches to any HTML element with minimal configuration.

---

### Usage

You can use the **click to copy** on any HTML element just by adding the `click-to-copy` attribute. It will automatically add the function to copy the data/value on the element. Once the user hovers, it will show a tooltip indicating **"Click to copy"** to copy the data and afterwards shows the **"Copied"** once the action is done.

HTML file: 
```html
<div class="text" click-to-copy>${prop.value}</div>
```

![Group 626494.png](.attachments/Group%20626494-0fb8557d-c0c3-4ef8-b634-7f8e1def4e26.png) ![Group 626495.png](.attachments/Group%20626495-bd2413c7-f8eb-4061-b85f-9203f3314ccd.png)


---
### State

| Name | Description | Visual
|--|--|--|
| Default | Standard appearance before any user interaction. | <img width="58" height="40" alt="image" src="https://github.com/user-attachments/assets/b60c4c3b-dccb-44ce-8974-39e48d8f4473" />
| Hover | The visual change displayed when a user hovers over the element with their cursor. | <img width="240" height="147" alt="image" src="https://github.com/user-attachments/assets/f9972b56-3bda-47b5-bc03-899ac37f5e60" />
| Active | The appearance of the element when it is being actively interacted with (clicking). | <img width="240" height="147" alt="image" src="https://github.com/user-attachments/assets/976abe16-5a06-424f-ac90-4039c1bd4a27" />
| Pressed | The appearance of the element after its clicked. | <img width="170" height="147" alt="image" src="https://github.com/user-attachments/assets/4b4a3e81-0d03-4916-b2e1-6e8fa3f29c64" />

---


### Events

| Name | Description | 
|--|--|
| `onHostclick` | Copies the data once clicked | 
| `onChangeTitle` | After the data is copied, it will show the  "Copied" message for 1 second and goes back to default | 
| `showTooltip` | Shows the tooltip when hovered with the "Click to copy" message |
| `hideTooltip` | Hides the tooltip when cursor move out of the element|

learn more about [Events](https://dev.azure.com/caplinq/Caplinq/_wiki/wikis/Caplinq.wiki/139/Usage)


