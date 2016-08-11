At a very high-level, here is a summary of what it takes to add a new translation to Icthus.

1. Open up the IcthusStoreGenerator target in Xcode. This target generates a pre-populated Core Data database that is embedded in the app on first launch. The database contains the `Translation` and `Book` objects that Icthus will display.
1. Add the source files for the new translation to the `IcthusStoreGenerator/Core Data Source Files` directory.
1. Write a parser that parses the source files into the XML format that Icthus recognizes and inserts the proper objects into Core Data. `USFXParser` and `WEBUSFXParser` are good examples of this.
1. Instantiate and run your parser in the `instantiateBooks` method of `main.m`.
1. Run the IcthusStoreGenerator target. This will make a new IcthusPrepopulatedStore.sqlite file. At this point if everything went well, you should be able to install a fresh copy of Icthus and choose your new translation from the settings view.
1. To make Icthus add your translation on an app update, increment the `CURRENT_DATABASE_VERSION` constant in `AppDelegate.h`.
1. Submit a Pull Request!