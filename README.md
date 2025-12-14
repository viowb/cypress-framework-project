//# cypress-framework-project
//Cypress Frame work


describe('My First Test Suite',()=>
    {

  it('Select date and validate dd/mm/yyyy',()=>
  {
    //to convert string number to integer, use Number mth in front of monthNumber string
    const monthNumber = "2"; //indexed at position 5 in the array to hard code it. But to have a flexible code, use .eq(monthNumber-1)
    const date = "14";
    const year = "2025";
    
    
    cy.visit('https://rahulshettyacademy.com/seleniumPractise/#/offers');
    //Open date picker
    cy.get(".react-date-picker__inputGroup").click();
    cy.get(".react-calendar__navigation__label").click();
    cy.get(".react-calendar__navigation__label").click();
    //Enter date values (DD / MM / YYYY)
    cy.contains("button",year).click();
    //use a class name to locate lists of all 12 months react-calendar__year-view__months__month"
    //use a list mthd to iterate individual months and request specific months 
    // using the eq (request mthd) to get the array of the elemnt at its indexed position
    cy.get(".react-calendar__year-view__months__month").eq(Number(monthNumber-1)).click();
    //to get the day, use abbr mthd
    cy.contains("abbr","14").click();
    //validate the display date with Assertion
    //note that the date display is in 3 child classes of the parent class, so put them in a list and iterate
    
    cy.get(".react-date-picker__inputGroup__input").each(($el,index) =>
    {
        //cy.wrap($el).invoke('val').then(function(text)
        //{
            //console.log(text)  // to see date displayed in logs
            //Validate with Assertion, 1st create a const of expectedlist
            const expectedlist= [monthNumber,date,year];

            cy.wrap($el).invoke('val').should('eq',expectedlist[index]);



        //})


    }


)
       
    

      })
  })
