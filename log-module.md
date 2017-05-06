A number of the modules in the dcm4che project send messages to slf4j while building and installing the application.  However, since the applications don't include configuration files for slf4j, log4j, and Apache Commons Logging, these statements are not processed correctly.

I therefore created a module org.dcm4che:dcm4che-log.  This is not a submodule of org.dcm4che:org.dcm4che-parent since that introduced a circular reference between dcm4che-parent and dcm4che-log.  I am trying to determine the best way to handle
this situation.

I have inserted a dependency to dcm4che-log in the dcm4che-parent module.  This means that the files contained in src/main/resources in dcm4che-log will be moved into a jar file that will be used as a dependency by all of the
submodules belonging to dcm4che-parent.
