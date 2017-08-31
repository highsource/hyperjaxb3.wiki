# Miscellaneous customizations

# Miscellaneous customizations

## Customizing JAXB context path

["Any"-type properties](Reference---single-page_2293780.html#Reference-singlepage-Generic(%22any%22-type)property) need a JAXB context for marshalling/unmarshalling operations. By default the context path of this JAXB context is derived from the compiled schemas. In some cases it may not be suitable and you may want to customize the context path. In order to do it, you may use the [`hj:jaxb-context`](http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/jaxb-context.html) customization element:

```
<xsd:element name="any" type="xsd:anyType">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:generated-property propertyName="Anything">
                <hj:jaxb-context contextPath="org.jvnet.hyperjaxb3.ejb.tests.po"/>
            </hj:generated-property>
        </xsd:appinfo>
    </xsd:annotation>
</xsd:element>
```

Produces:

```
    public static final String AnythingContextPath = "org.jvnet.hyperjaxb3.ejb.tests.po";

    public String getAnything() {
        if (JAXBContextUtils.isMarshallable(AnythingContextPath , this.getAny())) {
            return JAXBContextUtils.marshal(AnythingContextPath , this.getAny());
        } else {
            return null;
        }
    }

    public void setAnything(String target) {
        if (target!= null) {
            setAny(JAXBContextUtils.unmarshal(AnythingContextPath , target));
        }
    }
```

Icon
You can make the context path field non-final:

```
<hj:jaxb-context ...>
    <hj:field final="false"/>
</hj:jaxb-context>
```
