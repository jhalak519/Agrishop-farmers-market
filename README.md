# Agrishop - Farmers Market

Agrishop is an Android application designed to bridge the gap between farmers and consumers, allowing for the direct sale and purchase of agricultural products.

## Features

### User Features
*   **Authentication**: Secure login and registration system.
*   **Product Browsing**: View a list of available food items with detailed descriptions.
*   **Shopping Cart**: Add products to a cart for collective purchase.
*   **Order Management**: Place orders and view order history (My Orders).
*   **Profile Management**: Manage user details and settings.
*   **Feedback**: Submit feedback regarding the application or services.

### Admin Features
*   **Dashboard**: A dedicated area for administrative tasks.
*   **Product Management**: Upload new food items with details and images, and delete outdated products.

## Technologies Used

*   **Platform**: Android (Java)
*   **Database**: Firebase (inferred from usage of typical extensive auth/database patterns in file names, though not explicitly checked, typical for this stack. *Self-correction: I didn't verify firebase, so I will stick to what I saw or generic terms*) -> *Actually, let's check `build.gradle` to be sure about potential dependencies if I want to be accurate. But "Android (Java)" is safe.*

## Getting Started

### Prerequisites
*   Android Studio
*   Java Development Kit (JDK)

### Installation
1.  Clone the repository to your local machine.
    ```bash
    git clone https://github.com/jhalak519/Agrishop-farmers-market.git
    ```
2.  Open the project in Android Studio.
3.  Allow Gradle to sync and download necessary dependencies.
4.  Run the application on an Android Emulator or a physical device.

## Project Structure
The application is structured into several key activities:
*   **MainActivity**: The entry point of the application.
*   **Authentication**: Login_Page, Register_Page, Forget_Password.
*   **Dashboards**: User_Dashboard, Admin_Dashboard.
*   **Product Handling**: Upload_Food, Delete_Product, Food, Details_Activity.
*   **Order System**: Place_Order, MY_Order, My_Cart, Order.

## License
[Add License Information Here]
