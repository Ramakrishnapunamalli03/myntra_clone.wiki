# GOAL:
### To bulid a mynta_clone software using Database (MySQL) and python with frame work Django and for frontend HTML,CSS,JAVASCRIPT
# problem statment:
###  "Create a website that works like Myntra, where people can shop for clothes, accessories, and shoes. Users should be able to make accounts, put things in their shopping cart, and buy them. They should also be able to filter products, see details about each item, and manage their account. The website should also have a special part for administrators to add new products, manage categories, and see all the orders."
##  Database(MYSQL):
### we have created for the users,user_adress,user_payment,admin_type,admin_user,product,product_inventory,product_category,discount,cart_item,shopping_session,order_details,order_items,payment_details.
'''
CREATE TABLE user (
    id INT NOT NULL ,
    username VARCHAR(255) NULL,
    password TEXT NULL,
    first_name VARCHAR(255) NULL,
    last_name VARCHAR(255) NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    telephone INT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE user_address (
    id INT NOT NULL ,
    user_id INT NULL,
    address_line1 VARCHAR(255) NULL,
    address_line2 VARCHAR(255) NULL,
    city VARCHAR(255) NULL,
    postal_code VARCHAR(255) NULL,
    country VARCHAR(255) NULL,
    telephone VARCHAR(255) NULL,
    mobile VARCHAR(255) NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES user(id)
);

CREATE TABLE user_payment (
    id INT NOT NULL ,
    user_id INT NULL,
    payment_type VARCHAR(255) NULL,
    provider VARCHAR(255) NULL,
    account_no INT NULL,
    expiry_date DATE NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES user(id)
);

CREATE TABLE admin_type (
    id INT NOT NULL ,
    admin_type VARCHAR(255) NULL,
    permissions VARCHAR(255) NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id)
);



CREATE TABLE admin_user (
    id INT NOT NULL,
    username VARCHAR(255) NULL,
    password TEXT NULL,
    first_name VARCHAR(255) NULL,
    last_name VARCHAR(255) NULL,
    type_id INT NULL,
    last_login TIMESTAMP NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (type_id) REFERENCES admin_type(id)
);



CREATE TABLE product_inventory (
    id INT NOT NULL ,
    quantity INT NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    deleted_at TIMESTAMP NULL,
    PRIMARY KEY (id)
);

CREATE TABLE product (
    id INT NOT NULL,
    name VARCHAR(255) NULL,
    description TEXT NULL,
    SKU VARCHAR(255) NULL,
    category_id INT NULL,
    inventory_id INT NULL,
    price DECIMAL(10,0) NULL,
    discount_id INT NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    deleted_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (category_id) REFERENCES product_category(id),
    FOREIGN KEY (inventory_id) REFERENCES product_inventory(id),
    FOREIGN KEY (discount_id) REFERENCES discount(id)
);
CREATE TABLE product_category (
    id INT NOT NULL,
    name VARCHAR(255) NULL,
    description TEXT NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    deleted_at TIMESTAMP NULL,
    PRIMARY KEY (id)
);

CREATE TABLE payment_details (
    id INT NOT NULL,
    order_id INT NULL,
    amount INT NULL,
    provider VARCHAR(255) NULL,
    status VARCHAR(255) NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (order_id) REFERENCES order_details(id)
);

CREATE TABLE order_items (
    id INT NOT NULL,
    order_id INT NULL,
    product_id INT NULL,
    quantity INT NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (order_id) REFERENCES order_details(id),
    FOREIGN KEY (product_id) REFERENCES product(id)
);
CREATE TABLE order_details (
    id INT NOT NULL,
    user_id INT NULL,
    total DECIMAL(10,0) NULL,
    payment_id INT NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES user(id),
    FOREIGN KEY (payment_id) REFERENCES payment_details(id)
);

CREATE TABLE discount (
    id INT NOT NULL,
    name VARCHAR(255) NULL,
    description TEXT NULL,
    discount_percent DECIMAL(10,0) NULL,
    active TINYINT(1) NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    deleted_at TIMESTAMP NULL,
    PRIMARY KEY (id)
);

CREATE TABLE shopping_session (
    id INT NOT NULL,
    user_id INT NULL,
    total DECIMAL(10,0) NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES user(id)
);

CREATE TABLE cart_item (
    id INT NOT NULL,
    product_id INT NULL,
    session_id INT NULL,
    quantity INT NULL,
    created_at TIMESTAMP NULL,
    modified_at TIMESTAMP NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (product_id) REFERENCES product(id),
    FOREIGN KEY (session_id) REFERENCES shopping_session(id)
);
'''




