# duelofreigns 0.0.0 | Documentation

## Table of Contents

- [RequireAuth](#requireauth)
- [useAuth](#useauth)
- [AuthProvider](#authprovider)
- [signin](#signin)
- [signout](#signout)
- [Header](#header)
- [changeLanguage](#changelanguage)
- [sendMetrics](#sendmetrics)
- [Skin](#skin)
- [convertRarityIntoImage](#convertrarityintoimage)
- [SkinBuy](#skinbuy)
- [buySkin](#buyskin)
- [SkinSell](#skinsell)
- [determinePrices](#determineprices)
- [createSellSkin](#createsellskin)
- [BuyButtonComponent](#buybuttoncomponent)
- [handleClick](#handleclick)
- [BankPage](#bankpage)
- [InventoryPage](#inventorypage)
- [MarketPage](#marketpage)
- [WEBSITE_URL](#website_url)
- [ProfilePage](#profilepage)
- [getAppInstance](#getappinstance)

---

## RequireAuth

A component that wraps its children and ensures that the user is authenticated. If the user is not authenticated, redirects to the login page and saves the current location.


**Parameters**

- **props** (`Object`): The props object.
  - **props.children** (`React.ReactNode`): The components to render if the user is authenticated.

**Returns:** `React.ReactNode`: Returns the children if authenticated, otherwise navigates to the login page.

---

## useAuth

Hook that returns the authentication context.


**Returns:** `AuthContext`: The authentication context.

---

## AuthProvider

Provider that gives the authentication context to its children.


**Parameters**

- **children** (`React.FC`): The child components to be wrapped with the authentication context.

**Returns:** `React.ReactNode`: The wrapped child components with the authentication context.

---

## signin

Updates the user data when they connect.


---

## Header

Header component renders the navigation bar of the application, including links to various sections like Home, Library, Tutorial, Marketplace, Contact, Inventory, Profile, and Bank. It also includes login/logout functionality, language selection, and a responsive mobile menu toggle.


**Returns:** `JSX.Element`: The rendered header component with navigation and user actions.

---

## changeLanguage

Changes the language based on the value provided in the event object.


**Parameters**

- **initials** (`any`): The initials of the language.

---

## sendMetrics

Sends custom metrics to a Pushgateway server using a POST request. The metrics include the current path and a timestamp. The gateway URL is obtained from environment variables. This function is triggered when the window loads.

**Returns:** `void`

---

## Skin

Skin component renders a single skin card with details about the skin, including the seller, the skin's image, and its rarity. It includes a tooltip that displays the rarity level of the skin when hovering over the rarity icon.


**Parameters**

- **props** (`Object`): The component props.
  - **props.item** (`Object`): The skin item to be displayed.

**Returns:** `JSX.Element`: The rendered skin card component.

---

## convertRarityIntoImage

Converts the rarity level into corresponding image and text descriptions.


**Parameters**

- **rarity** (`number`): The rarity level of the skin.

**Returns:** `Object`: An object containing the image and text description of the rarity.

---

## SkinBuy

SkinBuy component renders a card for purchasing a skin item. It displays skin details, including the seller, price, rarity, and provides functionality for authenticated users to buy the skin. The component includes loading states, tooltips, and alerts for interaction feedback.

**Parameters**

- **item** (`Object`): The skin item to be displayed and purchased.
  - **item.skin** (`Object`): The details of the skin, including image and name.
  - **item.rarity** (`number`): The rarity level of the skin (0: None, 1: Common, 2: Rare, 3: Epic, 4: Legendary).
  - **item.user_seller** (`Object`): The seller of the skin.
  - **item.user_seller.name** (`string`): The name of the skin's seller.
  - **item.skin_sale** (`Object`): The sale details of the skin.
  - **item.skin_sale.price_without_commission** (`number`): The base price of the skin.
  - **item.skin_sale.fee** (`number`): The fee percentage applied to the base price.
  - **item.skin_sale.id** (`string`): The unique identifier for the skin sale.

**Returns:** `JSX.Element`: The rendered skin buy card component.

---

## buySkin

Handles the purchase of a skin by sending a POST request to the server. Updates the UI based on the success or failure of the purchase.


---

## SkinSell

SkinSell component renders a card for selling a skin item. It provides a form for the user to set a price, view the fees, and confirm the sale of the skin. The component includes a modal for confirming the sale, loading states, tooltips for skin rarity, and alerts for feedback on the sale process.


**Parameters**

- **item** (`Object`): The skin item to be displayed and sold.
  - **item.image** (`string`): The URL of the skin's image.
  - **item.name** (`string`): The name of the skin.
  - **item.rarity** (`number`): The rarity level of the skin (0: None, 1: Common, 2: Rare, 3: Epic, 4: Legendary).
  - **item.skinId** (`string`): The unique identifier of the skin.
  - **item.skinPropertyId** (`string`): The unique identifier of the skin's properties.

**Returns:** `JSX.Element`: The rendered skin sell card component.

---

## determinePrices

Handles input changes for setting the price and calculating the expected receive amount.

**Parameters**

- **ev** (`React.ChangeEvent<HTMLInputElement>`): The input change event.

---

## createSellSkin

Creates a sale for the skin by sending the sale data to the server. Updates the UI based on the success or failure of the sale.

---

## BuyButtonComponent

BuyButtonComponent is a button that initiates a Stripe checkout session when clicked, allowing users to purchase Ecopoco coins. It integrates with Stripe using the provided publishable key.


**Parameters**

- **props** (`Object`): The component props.
  - **props.publishableKey** (`string`): The Stripe publishable key used to initialize Stripe.

**Returns:** `JSX.Element`: The rendered button component.

---

## handleClick

Handles the button click event to start the Stripe checkout session. It sends a request to the server to create a checkout session and then redirects the user to the Stripe checkout page.


---

## BankPage

BankPage component displays the user's current Ecopoco balance and provides an option to purchase more Ecopoco coins through a Stripe checkout.


**Returns:** `JSX.Element`: The rendered bank page component.

---

## InventoryPage

InventoryPage component displays the user's skins, including those that are currently for sale. It separates the skins into two categories: all skins owned by the user and skins currently listed for sale.


**Returns:** `JSX.Element`: The rendered inventory page with user's skins and skins on sale.

---

## MarketPage

MarketPage component displays a marketplace where users can view and purchase skins available for sale. The component fetches skin sales data from a Firestore database, including details about each skin and the seller. It also provides an option for authenticated users to navigate to a selling page to list their own items for sale.


**Returns:** `JSX.Element`: The rendered marketplace page with skin items for sale and user interactions.

---

## WEBSITE_URL

Renders the PrivacyAndTerms page.

**Returns:** `JSX.Element`: The rendered PrivacyAndTerms page.

---

## ProfilePage

ProfilePage component allows the user to view and update their profile information, such as display name and email. It provides input fields for changing these details and a button to submit the updates.

**Returns:** `JSX.Element`: The rendered profile page component.

---

## getAppInstance

Returns the Firebase instance asynchronously.

**Returns:** `Promise<App>`: A promise resolving to the app instance.









