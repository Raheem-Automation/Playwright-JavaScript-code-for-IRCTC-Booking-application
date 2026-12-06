# Playwright-JavaScript-code-for-IRCTC-Booking-application

import { test, expect } from '@playwright/test';

test('IRCTC real website navigation and train search', async ({ page }) => {

    // 1. Open official IRCTC website
    await page.goto(
        'https://www.irctc.co.in/nget/train-search',
        { waitUntil: 'domcontentloaded' }
    );

    console.log('IRCTC website opened');

    // 2. Verify website
    await expect(page).toHaveURL(/irctc\.co\.in/);

    // 3. Inspect login page
    console.log('Complete login, CAPTCHA and OTP manually.');

    await page.pause();

    // 4. Inspect train search page
    console.log('Login completed. Locate the train search fields.');

    // 5. Inspect available UI elements
    const inputs = await page.locator('input').evaluateAll(elements =>
        elements.map(element => ({
            placeholder: element.placeholder,
            ariaLabel: element.getAttribute('aria-label'),
            type: element.type
        }))
    );

    console.log('Available input fields:', inputs);

    // 6. Inspect buttons
    const buttons = await page.locator('button').allTextContents();

    console.log('Available buttons:', buttons);

    // 7. Pause for manual train search and selection
    await page.pause();

    // 8. Inspect the current page
    console.log('Current URL:', page.url());

    await page.screenshot({
        path: 'irctc-booking-review.png',
        fullPage: true
    });

    console.log('IRCTC page inspection completed');

});

//Run command - Bash
npx playwright test --headed
