# Ejercicio 10.15

    cont = {}
    do_Get():
     if "Id" not in cookies:
      cookie("Id")= vhd()
      Set_cookie(cookie)
      cont["Id"] = 5
     if cont["Id"] != 0:
       cont["Id"] += -1
     else:
       cont["Id"] = 5