This article will cover the EntitySystem in this project. Other EntitySystems might vary, since the system is only a design pattern, not a piece of code in various languages.

Entity System (ES) is a technique for building computer games, with advantages in terms of: performance, extensibility, game-design.

If you want to read more about EntitySystems in general, visit http://entity-systems.wikidot.com.

## How to create a new entity
Creating an entity is very easy. Entities can only be created inside a level. Once you got the level instance call `level.getEntitySystem().createEntity()`. This will create your basic entity. The reason why we are using an ES (and not the typical Entity > LivingEntity > Monster > Mummy hierarchy) is flexibility. If one monster needs a code from another monster, it simply cannot use the same functions as the other one, unless you copy code. To avoid several code copies inside the system there are the so-called `EntityComponents`.

## Working with components
An EntityComponent is just a simple interface that can be implemented through new Components. 