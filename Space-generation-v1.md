###Initialization

- Set the `birthdate` to `Time.now`
- Set the `seed`
- Use the [[Basic Space Generator]]

###The Seed

1. create a string `foo` by
    a. join all the secrets with '+'
    b. append the `birthdate` seconds as string
2. set the `result` to `""`
3. add `foo` byte's ASCII as string
4. convert the `result` to a number
5. wrap around at `2 ** 32`