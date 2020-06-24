## Installation

If you plan on running outside [Laravel Homestead](https://laravel.com/docs/7.x/homestead), you can see the server requirements in the [Laravel docs](https://laravel.com/docs/7.x/installation#server-requirements).

### Starting the VM

Running the project using Homestead is quite simple. You will need the following software installed first:

- [Composer](https://getcomposer.org/download/)
- [Oracle VM VirtualBox](https://www.virtualbox.org/)
- [Vagrant](https://www.vagrantup.com/)
- [NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

Once you have the above installed, use Git to pull down a copy of the project to your local device. Now run:

1. `vagrant plugin install vagrant-hostsupdater` (This may be already installed, but does not hurt to run it)
2. `composer install`
3. `vagrant up`
4. `npm install` or `yarn` (if you prefer Yarn)

The commands 2-4 may take a few minutes to install there required packages for the project (including Laravel Homestead which is needed in the third command). The third command may take few minutes on it's own as it likely will have to download the latest Homestead VM from the internet.

Once all is completed you'll see the commands finish and then you will be able to access the sites from the following links:

- [https://project.local](https://project.local)
- [https://pma.project.local](https://pma.project.local)

The first link is to access the code base, the second is to access phpMyAdmin.

**NOTE:** You may see a SSL cert alert in your browser, this is because the Homestead certificates are self-signed, you can click `continue` in your browser as it's fine. The browser should understand and not alert you further. If you do continue to get this screen, you may want to add the Homestead cert to your trusted certificates in your computer - [You can do that here](https://sternerstuffdesign.com/2019/03/trust-laravel-homestead-ssl-certificates/)).


### ENV Details

The `.env` should have been copied from `.env.example` and the database details should already be setup and connected to the Homestead VM database. If you choose to you can modify the variables in there at any time.


### Migrating and Seeding

Once things are up and running, we don't automatically migrate or seed the database. There are a number of reasons not to do this: i.e. you may be resuming a previous VM and don't want to overwrite an existing DB on the vm.

So hopping into your terminal, run the following commands:

- If you just want to migrate only: `php artisan migrate`
- If you want to migrate AND seed: `php artisan migrate --seed`


### PHPMyAdmin

This is a handy tool to quickly access the database if your not using Sequel Pro or MySQL Workbench. It's installed on the subdomain `pma.project.local` and the login details are the root MySQL login for Laravel Homestead outlined in the docs, but also below:

- **Username:** `root`
- **Password:** `secret`

Once logged in you can see the database and data within them!


### Pausing / Halting the VM

With one quick command run in your prompt/terminal in the project folder, you can "pause" or halt the VM.

> vagrant halt


### SSH'ing into the VM

Another quick command run in the project folder can allow you to SSH into the VM.

> vagrant ssh

Once in you can `cd code` folder and see the code that's synced from your desktop into the VM. It's suggested you make your code changes outside the VM as they will be automatically synced into the VM.


## Running Composer / Yarn / NPM Commands

I like to run the NPM and Composer commands outside of the VM box, I've just have less issues with memory running them in my normal OS.
