describe('Final Quiz 1', () => {

  
  const login = () => {
    cy.visit('https://www.saucedemo.com/');
    cy.get('[data-test="username"]').type('standard_user');
    cy.get('[data-test="password"]').type('secret_sauce');
    cy.get('[data-test="login-button"]').click();
  };

  it('Verify Login Page', () => {
    cy.visit('https://www.saucedemo.com/');
    cy.url().should('include', 'saucedemo.com');
    cy.get('[data-test="username"]').should('exist');
    cy.get('[data-test="password"]').should('exist');
    cy.get('[data-test="login-button"]').should('exist');
    cy.get('.login_logo').should('be.visible').and('contain.text', 'Swag Labs');
  });

  it('Successful Login', () => {
    cy.visit('https://www.saucedemo.com/');
    cy.get('[data-test="username"]').type('standard_user');
    cy.get('[data-test="password"]').type('secret_sauce');
    cy.get('[data-test="login-button"]').click();
    
    cy.url().should('include', '/inventory.html');
    cy.get('[data-test="inventory-item"]').should('be.visible');
    cy.get('[data-test="shopping-cart-link"]').should('be.visible');
  });

  it('Invalid Login', () => {
    cy.visit('https://www.saucedemo.com/');
    cy.get('[data-test="username"]').type('invalid_user');
    cy.get('[data-test="password"]').type('invalid_password');
    cy.get('[data-test="login-button"]').click();

    cy.get('[data-test="error"]').should('be.visible');
    cy.url().should('not.include', '/inventory.html');
  });

  it('Logout', () => {
    login();
    cy.get('#react-burger-menu-btn').click();
    cy.get('[data-test="logout-sidebar-link"]').click();

    cy.url().should('eq', 'https://www.saucedemo.com/');
    cy.get('[data-test="login-button"]').should('be.visible');
  });

  it('Exercise 5: Verify Inventory Items', () => {
    login();
    cy.url().should('include', '/inventory.html');
    cy.get('[data-test="inventory-item"]').should('have.length.at.least', 1);
    
    cy.get('[data-test="inventory-item"]').each(($el) => {
      cy.wrap($el).find('[data-test="inventory-item-name"]').should('be.visible').and('not.be.empty');
      cy.wrap($el).find('[data-test="inventory-item-price"]').should('be.visible').and('not.be.empty');
      cy.wrap($el).find('img').should('be.visible').and('have.attr', 'src').should('not.be.empty');
      cy.wrap($el).find('button').should('be.visible').and('not.be.empty');
    });
  });

  it('Exercise 6: Sort Products', () => {
    login();
    
    
    cy.get('[data-test="product-sort-container"]').select('za');
    cy.get('[data-test="inventory-item-name"]').then(($items) => {
      const names = [...$items].map(el => el.innerText);
      const sortedNames = [...names].sort().reverse();
      expect(names).to.deep.equal(sortedNames);
    });

    
    cy.get('[data-test="product-sort-container"]').select('lohi');
    cy.get('[data-test="inventory-item-price"]').then(($items) => {
      const prices = [...$items].map(el => parseFloat(el.innerText.replace('$', '')));
      const sortedPrices = [...prices].sort((a, b) => a - b);
      expect(prices).to.deep.equal(sortedPrices);
    });
  });

  it('Exercise 7: View Product Details', () => {
    login();
    cy.get('[data-test="inventory-item-name"]').first().then(($nameEl) => {
      const productName = $nameEl.text();
      cy.wrap($nameEl).click();

      cy.get('.inventory_details_img').should('be.visible');
      cy.get('[data-test="inventory-item-name"]').should('be.visible').and('have.text', productName);
      cy.get('[data-test="inventory-item-desc"]').should('be.visible').and('not.be.empty');
      cy.get('[data-test="inventory-item-price"]').should('be.visible').and('not.be.empty');
    });
  });

  it('Exercise 8: Add Product to Cart', () => {
    login();
    cy.get('[data-test="inventory-item-name"]').first().then(($nameEl) => {
      const productName = $nameEl.text();
      cy.get('[data-test^="add-to-cart"]').first().click();
      cy.get('[data-test="shopping-cart-badge"]').should('be.visible').and('have.text', '1');
      cy.get('[data-test="shopping-cart-link"]').click();
      cy.get('[data-test="inventory-item-name"]').should('have.text', productName);
    });
  });

