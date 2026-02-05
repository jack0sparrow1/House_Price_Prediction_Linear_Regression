# House Price Crystal Ball

Ever wondered what your house might be worth? Me neither. But here we are anyway.

This is a painfully simple house price predictor built with simple linear regression. It's so simple, in fact, that it believes house prices are determined by exactly one thing: size. That's right. Location? Doesn't matter. Number of bathrooms? Irrelevant. Whether it's built on an ancient burial ground? Not in the model.

## What This Does

You give it a house size (in square feet, presumably), and it gives you back a price. The magic happens thanks to some synthetic data I generated (read: made up) and a linear regression model that learned the very complex relationship: bigger house = more money.

## How It Works (The "Technical" Part)

1. I create 100 imaginary houses with sizes that are kind of similar to each other
2. I assign them prices using the groundbreaking formula: `price = size × 50 + some random noise`
3. I train a model to discover this formula (which feels like teaching someone to rediscover that water is wet)
4. You enter a size, and the model uses its hard-earned knowledge to tell you that bigger numbers multiplied by 50 give you bigger numbers

## Running This Marvel

1. Make sure you have the required packages (streamlit, numpy, pandas, plotly, scikit-learn)
2. Run `streamlit run your_filename.py`
3. Marvel at the single number input field
4. Type in a house size
5. Click the predict button
6. Watch as it confirms that indeed, larger houses tend to cost more money

## Disclaimer

Please do not use this to make actual real estate decisions. If you buy or sell a house based on this application, you have completely missed the point of this being a simple learning project. The only thing this predicts with certainty is that if you show it to a real estate agent, they will either laugh or cry.

## The Grand Insight

After running this application, you will come away with one profound realization: linear regression can draw a straight line through points. Truly, we are living in the future.