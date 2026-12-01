Krakend XML
====

Enable XML encoding in KrakenD and the [Lura Project](https://luraproject.org/). See [supported encodings](https://www.krakend.io/docs/backends/supported-encodings/).

## Documentation

For more details, check the Go reference: https://pkg.go.dev/github.com/krakend/krakend-xml/v3

## Using it

Just register the module before parsing your config and everything will work smoothly

	xml.Register()

## Build the example

Go 1.8 is a requirement

	$ make

## Run

Running it as a common executable, logs are send to the stdOut and some options are available at the CLI

	$ ./krakend_xml_example
	Usage of ./krakend_xml_example:
	  -c string
	    	Path to the configuration filename (default "/etc/krakend/configuration.json")
	  -d	Enable the debug
	  -p int
	    	Port of the service
