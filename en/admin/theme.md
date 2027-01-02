---
title: Theme
description: Modify the look & feel of your wiki
published: true
date: '2027-01-02T01:27:13.033Z'
tags:
  - admin
editor: markdown
dateCreated: '2026-08-14T07:57:57.518Z'
---

# Overview

The **Theme** page of the **Administration Area** is where you change the look and feel of your wiki site.

These settings only apply to the site currently selected in the left sidebar. You need the `manage:theme` permission to change them.

> [!IMPORTANT]
> Click the **Apply** button in the top-right corner to save your changes. It saves the options of all the tabs.

# Appearance

The **Preview** section shows what your site looks like with the selected colors, before you save them. Use the buttons above it to switch between light and dark mode.

To go back to the original colors of a section, click its **Reset Defaults** button.

## Automatic Colors

Colors set to **Auto** are selected for you, based on your other colors. Click on one to choose your own instead. To go back to the automatic color, click the <kbd>:la:undo:</kbd> button next to it.

Some colors can be different in **Light** and **Dark** mode. They have a separate value for each.

> [!TIP]
> A warning is displayed when a text color is hard to read on its background. Choose a color with more contrast until the warning disappears.

## Main Colors

| Property | Description | Default Value |
| :-- | :-- | :-: |
| Dark Mode | Whether the site should be in dark mode by default. Not recommended for accessibility. Users can always choose the light or dark mode themselves. | :x: |
| Primary Color | The main color for primary action buttons and most form elements. | :block-color[#1976D2] |
| Secondary Color | The alternate color for secondary action buttons and for some other elements. | :block-color[#02C39A] |
| Accent Color | The accent color for elements that need to stand out or grab the user attention. | :block-color[#FF9800] |
| Header Color | The background color for the site top header. | :block-color[#000000] |
| Sidebar Color | The background color for the side navigation menu on content pages. | :block-color[#1976D2] |
{.table-leading-col}

## Header and Sidebar Text Colors

| Property | Description | Automatic Color |
| :-- | :-- | :-- |
| Header Text Color | The color for the text and icons in the site top header. | Black or white, whichever is easier to read. |
| Sidebar Text Color | The color for the text and icons in the side navigation menu. | Black or white, whichever is easier to read. |
{.table-leading-col}

## Page Content Colors

These colors have a separate value for light and dark mode.

| Property | Description | Automatic Color |
| :-- | :-- | :-- |
| Link Color | The color for links in page content. | The primary color, lightened in dark mode. |
| Heading Color | The color for headings in page content. | The primary color for top-level headings *(lightened in dark mode)* and the text color for the others. |
| Table Header Color | The background color for the header row of tables. Its text is automatically black or white. | Dark gray |
{.table-leading-col}

## Page Header and Footer Colors

These colors have a separate value for light and dark mode.

| Property | Description | Automatic Color |
| :-- | :-- | :-- |
| Page Header Color | The background color for the page title and the breadcrumbs above it. Its text and buttons are automatically black or white. | Light gray in light mode, dark gray in dark mode. |
| Footer Color | The background color for the footer. | Light gray in light mode, dark gray in dark mode. |
| Footer Text Color | The color for the text in the footer. | Gray. If you chose a footer color, black or white, whichever is easier to read. |
{.table-leading-col}

## Status Colors

| Property | Description | Automatic Color |
| :-- | :-- | :-: |
| Positive Color | The color for successful results and for actions that save or confirm. | :block-color[#02C39A] |
| Negative Color | The color for errors and for actions that delete or discard. | :block-color[#F03A47] |
{.table-leading-col}

> [!NOTE]
> The colors you choose do not apply to the administration area, which always uses the default colors. Users who have enabled a **Color Vision Deficiency** setting in their [profile](/guide/profile#accessibility) will also see different colors.

# Layout

| Property | Description | Default Value |
| :-- | :-- | :-: |
| Content Width | Should the content use all available viewport space or stay centered. | **Full Width** |
| Sidebar Position | On which side should the main site navigation sidebar be displayed. Select **Hide** to remove it. | **Left** |
| TOC Position | On which side should the Table of Contents sidebar be displayed for content pages. Select **Hide** to remove it. | **Right** |
| Invert Positions Above for RTL Languages | In a right-to-left language, such as Arabic or Hebrew, swap the sides selected above. | :white_check_mark: |
| Show Print Button | Should the print button be displayed on all pages. Note that this doesn't prevent the user from printing the page using the system dialog. | :white_check_mark: |
{.table-leading-col}

## Accessibility

| Property | Description | Default Value |
| :-- | :-- | :-: |
| Collapse Header on Scroll | Hide the breadcrumbs and shrink the page title while scrolling down a page. On a phone or tablet, this is always on. | :x: |
| Underline Links | Always underline links in page content, so that they can be told apart without relying on color. | :x: |
{.table-leading-col}

When one of these options is on, it applies to all users and they can't turn it off. When it's off, each user can still turn it on in their [profile](/guide/profile#accessibility).

## Animations

| Property | Description | Default Value |
| :-- | :-- | :-: |
| Show Linear Page Load Progress Bar | Display a thin progress bar along the top edge of the screen while a page is loading. | :white_check_mark: |
| Use Fade Transitions Between Pages | Cross-fade from one page to the next instead of switching instantly. Only in browsers that support view transitions. | :white_check_mark: |
{.table-leading-col}

# Code Blocks

Choose a different color theme for each mode. A preview is displayed below each one.

| Mode | Description | Default Value |
| :-- | :-- | :-: |
| Light Mode | The color theme for code blocks in light mode and when a page is printed. | **Github Dark** |
| Dark Mode | The color theme for code blocks in dark mode. | **Github Dark** |
{.table-leading-col}

> [!NOTE]
> Users who have enabled a **Color Vision Deficiency** setting in their [profile](/guide/profile#accessibility) always see the **Github** color theme.

# Code Injection

Add your own code to all the pages of the site.

| Property | Description | When it applies |
| :-- | :-- | :-- |
| CSS Override | CSS code to inject after the system default CSS. | As soon as you click **Apply**. Other users must reload the page. |
| Head HTML Injection | HTML code to be injected just before the closing head tag. Usually for script tags. | The next time a page is loaded. |
| Body HTML Injection | HTML code to be injected just before the closing body tag. | The next time a page is loaded. |
{.table-leading-col}

> [!CAUTION]
> A user with the `manage:theme` permission can inject malicious scripts using these fields. Use caution when handing out this permission.

To change the style of your page content, always start your CSS selectors with the `.page-contents` class. Otherwise, you could break other parts of the wiki, such as the editor or the administration area:

```css
.page-contents blockquote {
  font-style: italic;
}
```

> [!NOTE]
> - Injecting too much CSS code can result in poor page load performance.
> - Your code is not added to [data rooms](/guide/editors/data-room).
> - If you use a [Content Security Policy](/admin/security#content-security-policy), your scripts are allowed automatically. However, you may need to allow the servers they connect to.

