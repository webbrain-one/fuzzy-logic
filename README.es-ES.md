

# Fuzzy-Logic

La lógica difusa es un concepto matemático de conjuntos lógicos difusos.
Un elemento de un conjunto difuso pertenece a él en un rango entre cero y uno.

Lee mi [trabajo](http://writedown.eu/wp-content/uploads/2013/01/fuzzy-logik_fuzzy-regeln.pdf) sobre este tema en alemán.

## Instalación

Agrega esta línea al Gemfile de tu aplicación:

    gem 'fuzzy-logic'

Y luego ejecuta:

    $ bundle

O instálalo tú mismo como:

    $ gem install fuzzy-logic

## Uso

### Un conjunto difuso simple

    require 'fuzzy-logic'

    its_near_christmas = FuzzyLogic::Set.new(1) { |time|
      # la salida predeterminada es cero
      o = 0.0
      
      # la fecha debe estar en diciembre antes o el día 24
      if time.month == 12 and time.day <= 24 then
        # el conjunto es completamente verdadero cuando es el 20 de diciembre o posterior
        o = 1.0 if time.day >= 20

        # el conjunto es difuso cuando está entre el 6 y el 19
        o = 1.0 - (24.0 - time.day)/(24.0 - 6.0) if time.day >= 6 and time.day < 20.0
      end

      # simplemente el valor de retorno correcto
      o
    }
    
    its_near_christmas.get( Time.now )
    
    its_near_christmas.support( Time.new(2013, 12, 8) ) # => true
    its_near_christmas.support( Time.new(2013, 12, 6) ) # => false
    
    tis_near_christmas.core( Time.new(2013, 12, 23) )   # => true
    its_near_christmas.core( Time.new(2013, 12, 8) )    # => false

### Uso de Fuzzy-Generators

El valor devuelto es un Fuzzy-Set normal

    require 'fuzzy-logic'
    
    # generar un triángulo
    triangle = FuzzyLogic::Generate.triangle(10, 4) # el rango es (8..12) y el centro es 10 (8 y 12 son cero)
    
    # generar un trapecio
    trapez   = FuzzyLogic::Generate.trapezoid(10, 20, 30, 40) # ~soporte(10..40) y núcleo(20..30)
    
    # combinaciones
    triangle_and_trapez = FuzzyLogic::Generate.and(triangle, trapez)
    triangle_or_trapez  = FuzzyLogic::Generate.or( triangle, trapez)
    not_in_trapez       = FuzzyLogic::Generate.not( trapez )           # not (negación) funciona así: Set.new { |n| 1 - trapez.get(n) }

También existen métodos auxiliares para combinaciones

    # atajos para combinaciones
    triangle_and_trapez = triangle.and trapez
    triangle_or_trapez  = triangle.or  trapez
    not_in_trapez       = trapez.not

### Uso de Fuzzy-Collection

    require 'fuzzy-logic'
    
    temp = FuzzyLogic::Collection.new("temperatura en °C") { |testvalue|
      o = true
      if not testvalue.is_a? Numeric then
        o = false
      elsif testvalue > 100 or testvalue < -100 then
        o = false
      end
      o
    }
    
    temp[:hot] = FuzzyLogic::Generate.trapezoid(25, 35, 100, 101)
    temp[:cold] = FuzzyLogic::Generate.trapezoid(-101, -100, 5, 15)
    
    temp[:cool_to_warm] = FuzzyLogic::Generate.and( FuzzyLogic::Generate.not(temp[:hot]), FuzzyLogic::Generate.not(temp[:cold]))
    
    # o la versión corta
    temp[:cool_2_warm] = temp[:hot].not.and temp[:cold].not

    temp.get(20)
    # => { :cool_to_warm => 1.0, :cool_2_warm => 1.0 }

## Contribuir

1. Haz un fork del proyecto
2. Crea tu rama de funcionalidad (`git checkout -b my-new-feature`)
3. Confirma tus cambios (`git commit -am 'Añadir alguna funcionalidad'`)
4. Envía a la rama (`git push origin my-new-feature`)
5. Crea un nuevo Pull Request
