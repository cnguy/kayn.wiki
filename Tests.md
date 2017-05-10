As of May 10 3:40 AM, I have added a bunch of simple tests to test for regression (my code will be undergoing heavy refactoring soon).

To run these tests (if you wish to contribute or confirm functionality before testing out the library) just change ```.env.example```'s placeholder to your actual key and rename it to ```.env```.

Here's a shortcut:

```
git clone https://github.com/ChauTNguyen/kindred-api.git
mv .env.example .env && echo "YOUR_KEY" >> .env
yarn && yarn test
```