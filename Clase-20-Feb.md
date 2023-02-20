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

Si el servidor falla hay que guardar la tabla de cookies en una base de datos. Si hubiese mas de un servidor cada uno tendria una tabla diferente por lo que debe compartir una base de datos