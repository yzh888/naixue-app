# Milk Tea Ordering App (uni-app)

A cross-platform milk-tea ordering app in the style of a Chinese tea-shop chain, built with **uni-app (Vue)** and **uniCloud cloud functions** on Aliyun. Customers pick a store, browse the menu, place an order, pay and collect it.

## Features

- **Menu and ordering**: browse drinks by category, add to cart, choose a store
- **Take-away / pick-up**: order status on the pick-up tab
- **Checkout**: payment page and order remarks, with a payment-notification cloud function
- **Account**: login, member code, personal centre
- **Addresses**: list, add and edit delivery addresses

Tabs: Home · Order · Pick-up · Me

## Tech Stack

| Layer | Technologies |
|---|---|
| Front end | uni-app, Vue 2, Vuex |
| Back end | uniCloud cloud functions (Aliyun) |
| Targets | WeChat Mini Program, H5, App (via uni-app) |

## Project Structure

```
pages/                    index, menu, take-foods, mine, login, address, stores, pay, remark, member-code
components/               shared UI components
store/                    Vuex store
cloudfunctions-aliyun/    login, validateToken, goods, stores, order, pay, payment_notify, address (add / get / delete)
common/, static/          helpers and assets
```

## Running Locally

1. Open the project in **HBuilderX**.
2. Link a uniCloud (Aliyun) service space and upload the functions in `cloudfunctions-aliyun/`.
3. Run to a browser (H5) or the WeChat DevTools simulator.

> Practice project; the brand name and look are used for learning only.
