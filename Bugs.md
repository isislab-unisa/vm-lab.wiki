![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Captcha not working in the registration form

> The streamlit-authenticator new version has changed the `Helpers.generate_captcha()` function, that breaks the form.

### Workaround
Disable the Captcha in the `register.py` page or keep the version `0.4.1` of streamlit-authenticator.