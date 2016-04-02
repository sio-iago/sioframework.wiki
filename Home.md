# Welcome to the SIOFramework documentation!

SIOFramework is build with Slim Framework 2. The framework goal is to have a really flexible structure, allowing to easily add components and modules to the framework without refactoring.<br>

_This documentation is updated for v1.0.0_<br>

**A small tutorial about the framework will be provided soon.**


## 1. Configuration

### 1.1. conf/bootstrap.php

You can set Slim Framework for production mode setting debug to FALSE (default is TRUE)<br>

**$app->config('debug',FALSE);**<br>

This file also loads all the configuration files required to run the SIOFramework.<br>
If you remove a file from the config folder, update bootstrap.php.

### 1.2. conf/modules.php

Where you setup your application modules. Some modules come with the framework.<br><br>
Don't remove Common module, since it's the framework main module.<br>
It's recommended to use the Acl module for security, but not manatory.<br>
You can remove the other modules.

### 1.3. conf/session.php (Optional)

The SIOFramework uses Aura\Session as it's session manager. If you don't need session in your application, you can remove this file.

### 1.4. conf/routing.php (Don't touch)

Where the framework loads routing configurations from your modules.

### 1.5. conf/views.php (Careful)

Where the framework loads Twig information configurations.<br>
You can change the default views and resources directory here.<br>
Also, if you don't need views or don't want to use Twig, you can remove this file.

### 1.6. conf/filemanager.php (Optional)

The SIOFramework has a default file and image manager. If you don't want to use them, you can remove this file.

### 1.7. conf/database.php (Careful)

Where the framework loads Doctrine 2 ORM information configurations.<br>
Here you can setup your database information.<br>
Also, if you don't want to use Doctrine 2 ORM, you can remove this file.


## 2. Project Structure

Put all of your PHP classes and configuration files under src/ folder.<br><br>
Sample module configuration:<br>

+ src/SampleApp/Website/conf
+ src/SampleApp/Website/conf/routes.php
+ src/SampleApp/Website/Controller/
+ src/SampleApp/Website/Controller/WebsiteController.php
+ src/SampleApp/Website/Model/Contact.php

## 3. SIOForge

SIOForge is a code generation tool to help you develop your module.