Crear Sitio Web

Empezamos creando un módulo mediante comando. Abriremos la consola de comandos de windows y nos colocaremos en la carpeta donde tenemos instalado odoo. A continuación escribiremos:
runtime/python/python-oe.exe source/odoo.py scaffold Academy my-modules
Una vez hecho esto deberemos ir a la carpeta de odoo y abrir el archivo openerp-server.conf con un editor de texto y añadir en la línea de la ruta de los addons el modulo creado.
addons_path = source/addons,source/my-modules
Esto es para que cargue el módulo, sino tendríamos que haberlo creado dentro de la carpeta por defecto de los addons.
Iniciamos odoo; ejecutando el start.bat, y llendo a la pag http://localhost:8069; vamos a configuracion, modulos locales y buscamos el módulo creado academy, una vez seleccionado le daremos al botón instalar.
Vamos a la carpeta donde creamos el modulo source/my-modules/academy y editamos el archivo controlers.py añadiendole:
from openerp import http

class Academy(http.Controller):
    @http.route('/academy/academy/', auth='public')
    def index(self, **kw):
        return "Hello, world"
Paramos odoo ejecutando el stop.bat y volvemos a abrirlo. Deberemos actualizar el módulo que creamos, se hace como al instalarlo solo que ahora habrá un botón de actualizar. 
A continuación solo tendremos que ir a la pag http://localhost:8069/academy/academy y ya tendremos la página creada con un Hello world.
Templates
Para hacer el template en nuestra página deberemos cambiar el archivo controlers.py para ponerle:
class Academy ( http . Controller ): 
    @http.route ( '/academy/academy/' , auth = 'public' ) 
    def index ( self , ** kw ): 
        return http . request . render ( 'academy.index' , { 
            'teachers' : [ "Diana Padilla " , "Jody Caroll" , "Lester Vaughn" ], 
        })
Editar el archivo Templates.xml:
<openerp> 
    <data> 
        <template id= "index" > 
            <title> Academy </title> 
            <t t-foreach= "teachers" t-as= "teacher" > 
              <p><t t-esc= "teacher" /></p> 
            </t> 
        </template>
	</data>
</openerp>
Reiniciar odoo y actualizar el modulo. Tendremos algo parecido a esto en nuestra página:
Diana Padilla
Jody Caroll
Lester Vaughn
Almacenamiento de datos
Modificar el archivo models.py:
from openerp import models , fields , api 

class Teachers ( models . Model ): 
    _name = 'academy.teachers' 

    name = fields . Char ()
modificar el archivo _openerp_.py:
"datos" : [ 
        "seguridad / ir.model.access.csv ' ,
        'templates.xml' , 
    ],
y el archivo security/ir.model.access.csv:
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
 access_academy_teachers,access_academy_teachers,model_academy_teachers,,1,0,0,0
Creamos los datos de demostración en el archivo demo.xml:
<OpenERP> 
    <data> 
        <registro de id = "padilla" modelo = "academy.teachers" > 
            <field name = "nombre" > Diana Padilla </ field> 
        </ record> 
        <record id = "carroll" modelo = "academia .teachers " > 
            <field name = "nombre" > Jody Carroll </ field> 
        </ record> 
        <registro de id = "vaughn" modelo = "academy.teachers" > 
            <field name = "nombre" > Lester Vaughn </ field > 
        </ record>
    </ data> 
</ OpenERP>
Y para acceder a los datos modificaremos los siguientes archivos:
controlers.py:
class Academy ( http . Controller ): 
    @http.route ( '/academy/academy/' , auth = 'public' ) 
    def index ( self , ** kw ): 
        Teachers = http . request . env [ 'academy.teachers' ]
        return http . request . render ( 'academy.index' , { 
            'teachers' : Teachers . search ([])
        })
templates.xml:
<OpenERP> 
    <data> 
      <template id= "index" > 
            <title> Academy </title> 
            <t t-foreach= "teachers" t-as= "teacher" > 
                <p><t t-esc= "teacher.id" /> <t t-esc= "teacher.name" /></p>
            </t> 
        </template>
    </ data> 
</ OpenERP>
Reiniciamos odoo y actualizamos el módulo. Al ir a la página veremos algo similar al aso de los templates pero con los números id.
