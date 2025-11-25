# Playing Cards Project

This project displays **playing cards** using **HTML** and **CSS**, with a strong focus on **Flexbox layout techniques**. It demonstrates how to align items both at the container level (`align-items`) and at the individual item level (`align-self`), along with other CSS properties like `transform` for flipping elements.

---

## 🔹 Features

- **Flexbox Layout**
  - `.card` container uses `display: flex` to arrange `.left`, `.middle`, and `.right`.
  - Horizontal spacing is controlled with `justify-content: space-between`.
  - Vertical alignment is controlled using `align-items` (on container) and `align-self` (on individual sections).

- **Box Sizing**
  - All elements use `box-sizing: border-box` to ensure padding and border are included in the element's total width and height.
  - Prevents overflow and makes layout calculations easier:
    ```css
    * {
      box-sizing: border-box;
    }
    ```
  - This ensures that the `.card` width and height remain consistent even when padding and borders are applied.

- **Aligning with Flexbox**
  - **`align-items`** (used on parent `.card`) sets the **default vertical alignment for all sections**.
  - **`align-self`** (used on `.left`, `.middle`, `.right`) overrides the default for **specific sections**.  
    Example:
    ```css
    .left { align-self: flex-start; }   /* top */
    .middle { align-self: center; }     /* middle */
    .right { align-self: flex-end; }    /* bottom */
    ```
  - This demonstrates the key difference:  
    - `align-items` → affects all items in the container  
    - `align-self` → affects only the element it’s applied to

- **Flipping Elements**
  - `.flip` class rotates symbols 180° using `transform: rotate(180deg)` to mirror the right side of the card.

- **Color Coding**
  - `.red` class applies red color to hearts (♥) and diamonds (♦).

---

## 🔹 Key CSS Snippets

card container
```css
.card {
  display: flex;
  justify-content: space-between; /* horizontal spacing */
  width: 250px;
  height: 350px;
  padding: 8px;
  background-color: white;
  box-sizing: border-box;
  font-size: 30px;
}


left part
```css
.left {
  display: flex;
  flex-direction: column;
  align-self: flex-start; /* overrides container alignment */
}

middle part
```css
.middle {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-self: center; /* vertically centered individually */
  font-size: 80px;
}

right part
```css
.right {
  display: flex;
  flex-direction: column;
  align-self: flex-end; /* sticks to bottom individually */
}


flipped part
.flip {
  transform: rotate(180deg); /* mirrors symbols */
}