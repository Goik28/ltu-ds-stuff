# Assignment 1

**Student:** Samuel Babinski

**Contribution:** Individual submission. All data preparation, code, visualisations and this report were done by Samuel Babinski.

---

## Data and Tools

All data files were provided with the assignment:

- `wti-daily.csv` and `brent-daily.csv`: daily crude oil prices (WTI from 1986, Brent from 1987, both up to 2025)
- `sales.xlsx`: 1,000 supermarket sales records from January to March 2019
- `2.jpg`: an image (626 × 487 px, RGB) used for the image-processing tasks

Before any transformation, all three tables were checked for missing values and duplicate rows. None were found, so no rows had to be removed or filled.

**Libraries used:**

- **pandas**: loading the CSV/Excel files, grouping and aggregating data
- **NumPy**: converting the image into an array
- **Matplotlib**: all charts, subplot layouts (including GridSpec), annotations and number formatting
- **Pillow (PIL)**: opening the image, converting it to greyscale and applying filters

---

## Q1 & Q2 – Average yearly oil price, 1992–2002 (WTI and Brent)

**Question:** Plot the average price trend of oil from 1992 to 2002, from the WTI file (Q1) and from the Brent file (Q2).

**Data preparation:**

- Both files were loaded with the `Date` column parsed as a datetime and set as the index, as required.
- The daily prices were grouped by the year of the index and averaged, giving one average price per year.
- The yearly series were then sliced to the 1992–2002 range.

**[INSERT IMAGE: q1_q2.png]**

**Observation:** The two benchmarks follow almost the same path. Prices stayed in a narrow band (about $15–22) for most of the 1990s. They then fell sharply in 1998 to the lowest point of the period (WTI ≈ $14.4, Brent ≈ $12.8), and more than doubled by 2000 (WTI ≈ $30.4, Brent ≈ $28.7). After a small correction in 2001, both ended the period clearly above where they started.

---

## Q3 – Comparing WTI and Brent, with significant differences marked

**Question:** Compare the average prices of both oils from 1992 to 2002 and indicate significant differences with markers.

**Data preparation:**

- The yearly WTI and Brent series from Q1/Q2 were placed on the same axes.
- A new series was calculated as **WTI − Brent** for each year.
- The years with the **largest** and **smallest** difference were found with `idxmax()` and `idxmin()`. These two years are marked on the chart with coloured vertical lines and annotated with the size of the gap.

**[INSERT IMAGE: q3.png]**

**Observation:** WTI was more expensive than Brent in **every year** of the period, with a gap of between $1.19 and $1.72 per barrel. The prices **diverged most in 2000** (gap of 1.72), the same year prices peaked. They **converged most in 2002** (gap of 1.19). The gap stayed fairly stable overall: the two oils move together, and WTI keeps a small, consistent premium.

---

## Q4 – Sales by city

**Question:** Plot the city-wise distribution of sales, and show which city contributed the most to sales.

**Data preparation:**

- The sales table was grouped by `City`.
- Two values were calculated for each city: the **number of sales** (count of transactions) and the **revenue** (sum of `Total`).
- Both measures were plotted because "contributed the most" can mean either one, and they give different answers. The top city in each chart is highlighted in blue.

**[INSERT IMAGE: q4.png]**

**Observation:** The three cities are very balanced, with less than 4% between them on either measure. **Yangon** has the most transactions (340), but **Naypyitaw** brings in the most revenue (≈ 110.6k), even though it has the fewest transactions (328). Customers in Naypyitaw therefore spend more per purchase on average. By revenue, **Naypyitaw** is the city that contributes the most to sales.

---

## Q5 – Impact of payment method on sales

**Question:** Does the payment method have an impact on sales, and which payment method contributes the most?

**Data preparation:**

- The sales table was grouped by `Payment`.
- For each method, the **total revenue** (sum of `Total`) and the **average sale value** (mean of `Total`) were calculated.
- The total answers "which method contributes most". The average answers "does the method change how much customers spend".

**[INSERT IMAGE: q5.png]**

**Observation:** **Cash** contributes the most revenue (≈ 112.2k), closely followed by Ewallet (≈ 110.0k), with Credit card clearly last (≈ 100.8k). However, the average sale is **almost the same** for every method (≈ 319–326, about 2% apart). So the payment method has **no real impact on how much customers spend**. The differences in total revenue come from how *often* each method is used, not from bigger purchases. Credit card is used less often than the other two methods.

---

## Q6 – Applying six colormaps to an image

**Question:** Read `2.jpg` into a NumPy array, apply six different colormaps and show the results in six subplots.

**Data preparation:**

- Colormaps only apply to single-channel images, so the RGB image was first **converted to greyscale** (Pillow `convert("L")`).
- It was then turned into a 2-D NumPy array (487 × 626) of brightness values.
- The same array was displayed in a 2 × 3 grid with a different colormap in each subplot: `Greys`, `winter`, `plasma`, `hsv`, `hot` and `twilight`.

**[INSERT IMAGE: q6.png]**

**Observation:** The same brightness data looks very different depending on the colormap. **Sequential** maps such as `plasma` and `hot` keep the natural light-to-dark order and stay easy to read. `Greys` runs from white to black, so it shows the image as a **negative**. The **cyclic** maps `hsv` and `twilight` wrap around, so very dark and very bright areas get similar colours; this creates strong but misleading contrasts. The choice of colormap changes what the viewer notices first, so it should match the purpose of the visualisation.

---

## Q7 – Applying six filters in a custom layout

**Question:** Apply six basic filters to `2.jpg` and arrange them in 3 rows: 3 subplots in the first row, 1 in the second and 2 in the third.

**Data preparation:**

- Six filters from Pillow's `ImageFilter` module were applied to the original image: **Box Blur (radius 8)**, **Contour**, **Sharpen**, **Edge Enhance**, **Find Edges** and **Emboss**.
- The uneven layout was built with Matplotlib's **GridSpec** on a 3 × 6 grid. Six columns allow both a 3-way split (2 columns per image in row 1) and a 2-way split (3 columns per image in row 3). The middle image spans all 6 columns.

**[INSERT IMAGE: q7.png]**

**Observation:** The filters fall into two groups. **Box Blur**, **Sharpen** and **Edge Enhance** keep the photo recognisable and only change how soft or crisp it looks: blur removes the fine skin texture, while sharpen and edge enhance make it stand out more. **Contour**, **Find Edges** and **Emboss** remove colour and keep mostly the outlines. The crocodile's scales and teeth stay clearly visible in these, because they have the strongest edges in the image. The background water and sky almost disappear in them, because they are smooth areas.
