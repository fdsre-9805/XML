# XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE timeTable [
<!ELEMENT timeTable (complexes, lessons)>
<!ELEMENT complexes (complex+)>
<!ELEMENT lessons (lesson+)>
<!ELEMENT complex (name, address)>
<!ELEMENT lesson (date, time)>
<!ELEMENT name (#PCDATA)>
<!ELEMENT address (#PCDATA)>
<!ELEMENT date (#PCDATA)>
<!ELEMENT time (#PCDATA)>
<!ATTLIST complex code ID #REQUIRED>
<!ATTLIST lesson no CDATA #REQUIRED>
<!ATTLIST lesson complex IDREF #REQUIRED>
]>

<timeTable>
  <complexes>
    <complex code="IT001">
      <name>IT-завод "Техноложа"</name>
      <address>ул. Ленина, д. 25</address>
    </complex>
    <complex code="IT002">
      <name>Киберспортивный клуб "VENOM"</name>
      <address>пр. Ленина, д. 42</address>
    </complex>
    <complex code="IT003">
      <name>Дата-центр "Отличная память"</name>
      <address>ул. Ленина, д. 13</address>
    </complex>
    <complex code="IT004">
      <name>IT-конференции "+VIBE"</name>
      <address>пр. Ленина, д. 77</address>
    </complex>
  </complexes>
  
  <lessons>
    <lesson no="101" complex="IT001">
      <date>25.09.2025</date>
      <time>09:00-10:30</time>
    </lesson>
    <lesson no="102" complex="IT002">
      <date>25.09.2025</date>
      <time>11:00-12:30</time>
    </lesson>
    <lesson no="103" complex="IT003">
      <date>25.09.2025</date>
      <time>14:00-15:30</time>
    </lesson>
    <lesson no="104" complex="IT004">
      <date>26.09.2025</date>
      <time>10:00-11:30</time>
    </lesson>
  </lessons>
</timeTable>
