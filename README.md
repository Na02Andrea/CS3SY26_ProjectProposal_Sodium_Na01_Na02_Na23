# CS3SY26_ProjectProposal by Aline Teresa Mendoza from CS Unit of PSHS


## Project Proposal Template:
### Project Title or Name of the Application	: Bunkin’ Burgers
### Section			   	      : 9-Sodium
### Group Members			    : Abrojena, Ancheta, Santos
### Date (Proposal Date)  : December 22, 2026
### Project Description:

- A brief summary of the project description and the need for it.

- Describes system components, features, and expected outputs clearly and logically. NOTE: Clearly described the elements(classes), their attributes and methods and how they will interact with each other.

- Include the description as well of your target demographics as the user of your application. 

- The description is then followed by the class diagram, depicting clearly what was described.

- - -

Bunkin’ Burgers will be a game where the user can simulate running a shop. It follows the narrative of a person who is left to manage their friend's shop for 5 days while the friend is away on vacation. 

Throughout this period, the player has to manage personal expenses and balance business operations to avoid being in debt. The game aims to provide an interactive and entertaining environment where players can experience managing finances through simulation. Through it, players can develop an understanding of financial responsibility and decision-making. 

The game consists of five days that are split into five rounds representing different periods of the day. The user starts at day 1 with a set amount of money. During every round, except the third, the user must choose exactly one activity. These activities include restocking, hiring, firing, changing prices, saving, or paying outstanding debts. The third round is dedicated to operating the shop, during which employees sell available items to customers. When a user chooses to restock, hire, fire, or change prices, they can choose which item/person/supplier to do it to/with (e.g. amongst 5 employees, they can fire the employee named "Bob"). 

At the end of each day, the user must pay expenses associated with running the shop and maintaining personal needs such as electricity bills and groceries. If the user remains in debt for three consecutive days, the game ends. Otherwise, they continue to manage the shop until the game is completed.


The game is expected to output the following:

The user’s current balance, savings, and debt

The shop’s available inventory, item prices, and quantities

The shop’s current employees and their salaries

Revenue generated

The user’s current day, round, and personal expenses.

The game’s final outcome based on player’s financial performance

Game class - manages overall progression and execution of the simulation. Its attributes is_running, current_user, current_round, max_rounds, current_day, and max_days keep track of the game’s current state, which includes the active player and the remaining rounds and days.

Its methods, start_game(), next_round(), next_day(), and check_game_over(), control the progression of the simulation and determine when gameplay should end.

User class - represents the player responsible for managing the shop and making decisions. Its attributes include the player’s name, balance, savings, debt, personal expenses, shop expenses, days in debt, and debt status.

Its methods, restock(), hire(), fire(), change_price(), save_money(), and pay_debt(), choose_action(), allow the player to perform different activities throughout the game.

Shop class - represents the business managed by the player. Its attributes include the shop’s name, operational status, owner, list of employees, list of stock items, total revenue, and total expenses.

Its methods, hire_employee(), fire_employee(), add_stock(), remove_stock(), calculate_daily_sales(), calculate_expenses(), and calculate_profit(), manage the shop.

Employee class - represents the workers hired to assist with shop operations. Its attributes include name, work_status, and salary, which describe each employee’s identity, employment status, and compensation.

Its methods, sell_to_customers() and boost_sales(), represent the employee's role in generating sales.

StockItem class - represents the products available for purchase in the shop. Its attributes include name, item_price, quantity, and total_sold.

Its methods, restock(), sell(), check_quantity(), calculate_stock_value(), and is_available(), manage the product's inventory and availability.

Customer class - represents the customers who purchase products during the shop’s operation period. Its attributes include customer_id, list_of_preferred_items, and purchase_quantity.

Its methods, choose_item() and buy_item(), allow customers to select products and attempt purchases.

The Game and User classes have a one-to-one association where each game session manages one active user, represented by current_user attribute. The User and Shop classes have one-to-one association since each user manages exactly one shop and the shop maintains a reference to its manager through owner attribute. The Shop and Employee classes have a one-to-many aggregation relationship as a shop can have zero or more employees with each employee belonging to one shop at a time. The Shop and StockItem classes have a one-to-many aggregation relationship, where the shop maintains a collection of zero or more stock items. The Shop and Customer have a one-to-many association as a shop can serve multiple customers while customers interact with the shop to purchase products. Lastly, the Customer and StockItem classes have a many-to-many association, as multiple customers may prefer the same product, while each customer can have many preferred products.

The target audience for this application are aspiring entrepreneurs and gamers as this application is designed with entertainment, experience, and education in mind.

link to class diagram:
https://drive.google.com/file/d/19Oe6x-M1H34ODVzIEw4E8MR5fxn6NpCu/view?usp=drivesdk

Note - other methods in the class diagram not mentioned in the project description function more as buttons in the game visually.

### Goals:

Long-term outcomes of our project include developing an interactive program that introduces users to fundamental principles of financial management, and to encourage responsible financial decision-making and develop a basic understanding of business operations through engaging gameplay experience.

Objective 1: Develop an engaging shop management simulation that allows users to experience challenges of running a business.

Objective 2: Introduce users to basic financial management by using concepts such as budgeting, saving, and managing debts.

Objective 3: Provide aspiring entrepreneurs with a simplified simulation of business operations, allowing them to practice making decisions related to management, pricing, and daily expenses before exploring real-world entrepreneurship.


[Click here for Rubrics and Sample projects](https://docs.google.com/document/d/1xKd1CqK6DcNWS2_oJPBNtY5n3I3Hqiw8FY3W295Iqfk/edit?usp=sharing)
