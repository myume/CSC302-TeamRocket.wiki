Welcome to the CSC302-TeamRocket wiki!

## Documentation

Documentation can be found in our [Github Wiki](https://github.com/menghaoyu2002/CSC302-TeamRocket/wiki)

## Meeting Notes

Meeting notes can be found in our [meeting-notes folder](https://github.com/menghaoyu2002/CSC302-TeamRocket/tree/main/meeting-notes)

## Roadmap

The roadmap can be found in the the [root directory](https://github.com/menghaoyu2002/CSC302-TeamRocket) of our repo in a file named [ROADMAP.md](https://github.com/menghaoyu2002/CSC302-TeamRocket/blob/main/ROADMAP.md)

## Setup

This setup assumes that you are in the root directory of our project, and will break if you are not.

NOTE: it is highly recommended that you run each of our shell scripts as follows where script.sh is the name of the script.

```bash
chmod +x ./scripts/*
sudo ./scripts/script.sh
```

For the sake of making the process of running each script a single command we have reduced it to one command. We also chose to omit the sudo command since it would be another dependency for us to manage.

Also note that our setup currently only supports Ubuntu, Debian, Fedora, CentOS. And only supports the package managers apt, dnf, and yum.

We chose to only support these OS because docker is only supported (without binaries) on CentOS, Debian, Fedora, Ubuntu, SLES, and RHEL. For the sake of supporting a more modern and commonly used linux, we chose to omit SLES and RHEL. Although the same setup works with Debian and Ubuntu derivatives, it seemed infeasible to manage such a large number of distros. We've handled this case via referring the user to the manual install page.

If your machine is running something else, you should get an informative error message telling you to install manually.

We have not handled the case where shell scripts cannot be run on the machine, i.e. sh is not available. This seemed like a unlikely situation seeing as that the machine could be assumed to be running a modern linux.

### **Why is admin permissions required?**

We need elevated permissions in order to install docker onto your machine. There is no way around it.

Futhermore, when docker is installed, elevated permissions are required to run any docker command. This is because the user is not yet added to the docker group, which would require another step, and even when automated, will still require the user to logout or restart the machine.

### **Installing Dependencies**

This script installs docker and all our dependencies.

```bash
su -c './scripts/install.sh'
```

### **Building the Application**

This script builds our docker container.

```bash
su -c 'docker compose build'
```

### **Running the Application**

This script runs our docker container, i.e. the application.

```bash
su -c 'docker compose up'
```

### **Running Tests**

This script runs all our tests.

```bash
su -c './scripts/test.sh'
```

## Using the Application
Upon running the application, you are met with a page where you can input a Country Name, Start Year, and End Year and click Add Country to add the information for the given country into the graph. You can add multiple countries and leaving Start or End Year blank will just show all data possible for the given country:
<img width="1275" alt="image" src="https://user-images.githubusercontent.com/71408986/205469265-566c80c0-e76f-4195-986f-a2fa4cb87605.png">

In the legend below the graph, you can click on a country name to display more info about that country, as well as a button to remove the country from the graph if you wish:
<img width="1259" alt="image" src="https://user-images.githubusercontent.com/71408986/205469326-b698705b-dd77-429f-8183-42f7bf991d12.png">

You can hover your cursor over the graph to view the data in more detail:
<img width="1262" alt="image" src="https://user-images.githubusercontent.com/71408986/205469360-e77e89f1-f3aa-4202-b1b3-7cd08aa838bd.png">

You can also click and drag over an area of the graph to zoom in:
<img width="1255" alt="image" src="https://user-images.githubusercontent.com/71408986/205469393-9866f3da-0440-48cc-a6f3-8931bdb5e04f.png">
This also leaves you with a button to zoom out if you wish:
<img width="1263" alt="image" src="https://user-images.githubusercontent.com/71408986/205469414-239f7bc8-ba79-4b7c-8012-9242c036442c.png">

