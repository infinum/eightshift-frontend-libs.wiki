Implementation of this lib inside your project is not an easy task.
We have created a boilerplate repository with Eightshift-Blocks. For detailed implementation and in action view check the [WordPress Boilerplate internal repo](https://github.com/infinum/eightshift-boilerplate-internal).


**To be able to incorporate this lib inside your project you need to have:**
1. A Webpack build tool for your Editor and Frontend scripts and styles. An example can be found [here](https://github.com/infinum/eightshift-boilerplate-internal/tree/develop/webpack).
2. [Eightshift-libs](https://github.com/infinum/eightshift-libs/).

**Implementation process:**
1. If you have an existing Webpack config, look at how the config is set up in [WordPress Boilerplate internal repo](https://github.com/infinum/eightshift-boilerplate-internal) and merge any changes you have.
2. Extend `class-blocks.php` in your project and provide necessary methods.
3. Extend `class-enqueue.php` in your project and provide necessary methods.
4. Copy the `blocks` folder to your project in the `src` folder.
5. Rename all `eigthshift-boilerplate` and `Eightshift_Boilerplate` for your specific project.
6. Add your `class-blocks.php` and `class-enqueue.php` to the main services registration process.
7. Run Webpack watch and start developing.
8. Good luck.
