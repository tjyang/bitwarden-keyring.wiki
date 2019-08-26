Welcome to the bitwarden-keyring wiki!
* python module dependency.
```

  311  sudo pip3 install pytest
  325  sudo pip3 install pytest-cov  pytest-mock
  342  sudo pip3 install bitwarden-keyring
  344  sudo pip3 install  asn1crypto six cffi pycparser  --upgrade
  345  sudo pip3 install bitwarden-keyring
```

* pytest on test_bitwarden_keyring.py
```
[me@linux01 tests]$ /usr/local/bin/pytest
======================================================================================================= test session starts ========================================================================================================
platform linux -- Python 3.6.8, pytest-5.1.1, py-1.8.0, pluggy-0.12.0 -- /usr/bin/python3.6
cachedir: .pytest_cache
rootdir: /home/tjyang/github/bitwarden-keyring, inifile: setup.cfg
plugins: mock-1.10.4, cov-2.7.1
collected 48 items

test_bitwarden_keyring.py::test_get_db_location_env PASSED                                                                                                                                                                   [  2%]
test_bitwarden_keyring.py::test_get_db_location_platform PASSED                                                                                                                                                              [  4%]
test_bitwarden_keyring.py::test_open_db PASSED                                                                                                                                                                               [  6%]
test_bitwarden_keyring.py::test_open_db_no_db PASSED                                                                                                                                                                         [  8%]
test_bitwarden_keyring.py::test_extract_logged_user[user0-None] PASSED                                                                                                                                                       [ 10%]
test_bitwarden_keyring.py::test_extract_logged_user[user1-a] PASSED                                                                                                                                                          [ 12%]
test_bitwarden_keyring.py::test_bitwarden_cli_installed[None-False] PASSED                                                                                                                                                   [ 14%]
test_bitwarden_keyring.py::test_bitwarden_cli_installed[yay-True] PASSED                                                                                                                                                     [ 16%]
test_bitwarden_keyring.py::test_extract_domain_name[yay-yay] PASSED                                                                                                                                                          [ 18%]
test_bitwarden_keyring.py::test_extract_domain_name[http:/yay-yay] PASSED                                                                                                                                                    [ 20%]
test_bitwarden_keyring.py::test_extract_domain_name[http:/yay.example.com-example.com] PASSED                                                                                                                                [ 22%]
test_bitwarden_keyring.py::test_extract_domain_name[http:/login:password@yay.example.com/bla?yay=1-example.com] PASSED                                                                                                       [ 25%]
test_bitwarden_keyring.py::test_ask_for_session PASSED                                                                                                                                                                       [ 27%]
test_bitwarden_keyring.py::test_ask_for_session_command[True-unlock] PASSED                                                                                                                                                  [ 29%]
test_bitwarden_keyring.py::test_ask_for_session_command[False-login] PASSED                                                                                                                                                  [ 31%]
test_bitwarden_keyring.py::test_wrong_password[{}-False] PASSED                                                                                                                                                              [ 33%]
test_bitwarden_keyring.py::test_wrong_password[Username or password is incorrect.-True] PASSED                                                                                                                               [ 35%]
test_bitwarden_keyring.py::test_wrong_password[Invalid master password.-True] PASSED                                                                                                                                         [ 37%]
test_bitwarden_keyring.py::test_bw[None-args0] PASSED                                                                                                                                                                        [ 39%]
test_bitwarden_keyring.py::test_bw[foo-args1] PASSED                                                                                                                                                                         [ 41%]
test_bitwarden_keyring.py::test_bw_error PASSED                                                                                                                                                                              [ 43%]
test_bitwarden_keyring.py::test_bw_wrong_password PASSED                                                                                                                                                                     [ 45%]
test_bitwarden_keyring.py::test_match_credentials PASSED                                                                                                                                                                     [ 47%]
test_bitwarden_keyring.py::test_select_single_match[matches0-None] PASSED                                                                                                                                                    [ 50%]
test_bitwarden_keyring.py::test_select_single_match[matches1-None] PASSED                                                                                                                                                    [ 52%]
test_bitwarden_keyring.py::test_select_single_match[matches2-a] PASSED                                                                                                                                                       [ 54%]
test_bitwarden_keyring.py::test_select_single_match_error PASSED                                                                                                                                                             [ 56%]
test_bitwarden_keyring.py::test_display_credentials PASSED                                                                                                                                                                   [ 58%]
test_bitwarden_keyring.py::test_display_credential[cred0-no name - yay] PASSED                                                                                                                                               [ 60%]
test_bitwarden_keyring.py::test_display_credential[cred1-pouet - yo] PASSED                                                                                                                                                  [ 62%]
test_bitwarden_keyring.py::test_select_from_multiple_matches PASSED                                                                                                                                                          [ 64%]
test_bitwarden_keyring.py::test_select_match_single PASSED                                                                                                                                                                   [ 66%]
test_bitwarden_keyring.py::test_select_match_multiple PASSED                                                                                                                                                                 [ 68%]
test_bitwarden_keyring.py::test_get_session_environ PASSED                                                                                                                                                                   [ 70%]
test_bitwarden_keyring.py::test_get_session_environ_wrong_session PASSED                                                                                                                                                     [ 72%]
test_bitwarden_keyring.py::test_confirm_delete_yes PASSED                                                                                                                                                                    [ 75%]
test_bitwarden_keyring.py::test_confirm_delete_no PASSED                                                                                                                                                                     [ 77%]
test_bitwarden_keyring.py::test_get_session_login PASSED                                                                                                                                                                     [ 79%]
test_bitwarden_keyring.py::test_get_session_unlock PASSED                                                                                                                                                                    [ 81%]
test_bitwarden_keyring.py::test_get_password PASSED                                                                                                                                                                          [ 83%]
test_bitwarden_keyring.py::test_encode PASSED                                                                                                                                                                                [ 85%]
test_bitwarden_keyring.py::test_set_password PASSED                                                                                                                                                                          [ 87%]
test_bitwarden_keyring.py::test_delete_password PASSED                                                                                                                                                                       [ 89%]
test_bitwarden_keyring.py::test_bitwarden_backend_prio_not_installed PASSED                                                                                                                                                  [ 91%]
test_bitwarden_keyring.py::test_bitwarden_backend_prio_installed PASSED                                                                                                                                                      [ 93%]
test_bitwarden_keyring.py::test_bitwarden_backend_get_password PASSED                                                                                                                                                        [ 95%]
test_bitwarden_keyring.py::test_bitwarden_backend_set_password PASSED                                                                                                                                                        [ 97%]
test_bitwarden_keyring.py::test_bitwarden_backend_delete_password PASSED                                                                                                                                                     [100%]

----------- coverage: platform linux, python 3.6.8-final-0 -----------
Name                                                                   Stmts   Miss Branch BrPart  Cover   Missing
------------------------------------------------------------------------------------------------------------------
/usr/local/lib/python3.6/site-packages/bitwarden_keyring/__init__.py     155      0     36      0   100%
Coverage HTML written to dir htmlcov


======================================================================================================== 48 passed in 0.53s ========================================================================================================
[me@linux01 tests]$

```

* debug
```
 python3 -mpdb /usr/local/bin/pytest test_bitwarden_keyring.py
```