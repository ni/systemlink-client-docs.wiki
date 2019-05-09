<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.Tag

## Contents

- [BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')
- [DateTimeTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [DateTimeTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')
- [DoubleTagAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagAggregates')
  - [#ctor(count,min,max,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates-#ctor-System-Int32,System-Double,System-Double,System-Double- 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagAggregates.#ctor(System.Int32,System.Double,System.Double,System.Double)')
  - [Max](#P-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates-Max 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagAggregates.Max')
  - [Min](#P-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates-Min 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagAggregates.Min')
- [DoubleTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [DoubleTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')
- [Int32TagAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagAggregates')
  - [#ctor(count,min,max,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates-#ctor-System-Int32,System-Int32,System-Int32,System-Double- 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagAggregates.#ctor(System.Int32,System.Int32,System.Int32,System.Double)')
  - [Max](#P-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates-Max 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagAggregates.Max')
  - [Min](#P-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates-Min 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagAggregates.Min')
- [Int32TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [Int32TagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')
- [NonNumericTagValueReader\`1](#T-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1 'NationalInstruments.SystemLink.Clients.Tag.Core.NonNumericTagValueReader`1')
  - [#ctor(reader,tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.NonNumericTagValueReader`1.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(reader,path,dataType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.NonNumericTagValueReader`1.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [DeserializeValue()](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-DeserializeValue-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates,NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates@- 'NationalInstruments.SystemLink.Clients.Tag.Core.NonNumericTagValueReader`1.DeserializeValue(NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates,NationalInstruments.SystemLink.Clients.Tag.Values.TagAggregates@)')
  - [TryParseValue(serializedValue,value)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-TryParseValue-System-String,`0@- 'NationalInstruments.SystemLink.Clients.Tag.Core.NonNumericTagValueReader`1.TryParseValue(System.String,`0@)')
- [NumericTagAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Values-NumericTagAggregates 'NationalInstruments.SystemLink.Clients.Tag.Values.NumericTagAggregates')
  - [#ctor(count,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-NumericTagAggregates-#ctor-System-Int32,System-Double- 'NationalInstruments.SystemLink.Clients.Tag.Values.NumericTagAggregates.#ctor(System.Int32,System.Double)')
  - [Mean](#P-NationalInstruments-SystemLink-Clients-Tag-Values-NumericTagAggregates-Mean 'NationalInstruments.SystemLink.Clients.Tag.Values.NumericTagAggregates.Mean')
- [NumericTagValueReader\`2](#T-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2 'NationalInstruments.SystemLink.Clients.Tag.Core.NumericTagValueReader`2')
  - [#ctor(reader,tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.NumericTagValueReader`2.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(reader,path,dataType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.NumericTagValueReader`2.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [CreateAggregates(count,min,max,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-CreateAggregates-System-Int32,`0,`0,System-Double- 'NationalInstruments.SystemLink.Clients.Tag.Core.NumericTagValueReader`2.CreateAggregates(System.Int32,`0,`0,System.Double)')
  - [DeserializeValue()](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-DeserializeValue-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates,`1@- 'NationalInstruments.SystemLink.Clients.Tag.Core.NumericTagValueReader`2.DeserializeValue(NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates,`1@)')
  - [TryParseValue(serializedValue,value)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-TryParseValue-System-String,`0@- 'NationalInstruments.SystemLink.Clients.Tag.Core.NumericTagValueReader`2.TryParseValue(System.String,`0@)')
- [SerializedTagWithAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates')
  - [#ctor(path,type,value)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String)')
  - [#ctor(path,type,value,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-DateTimeOffset- 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.DateTimeOffset)')
  - [#ctor(path,type,value,count,min,max,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-Int32},System-String,System-String,System-Nullable{System-Double}- 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.Nullable{System.Int32},System.String,System.String,System.Nullable{System.Double})')
  - [#ctor(path,type,value,timestamp,count,min,max,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-DateTimeOffset,System-Nullable{System-Int32},System-String,System-String,System-Nullable{System-Double}- 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.DateTimeOffset,System.Nullable{System.Int32},System.String,System.String,System.Nullable{System.Double})')
  - [Count](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Count 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Count')
  - [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-DataType 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.DataType')
  - [Max](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Max 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Max')
  - [Mean](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Mean 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Mean')
  - [Min](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Min 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Min')
  - [Path](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Path 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Path')
  - [Timestamp](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Timestamp 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Timestamp')
  - [Value](#P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Value 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates.Value')
- [StringTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [StringTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')
- [TagAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates 'NationalInstruments.SystemLink.Clients.Tag.Values.TagAggregates')
  - [#ctor(count)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates-#ctor-System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagAggregates.#ctor(System.Int32)')
  - [Count](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates-Count 'NationalInstruments.SystemLink.Clients.Tag.Values.TagAggregates.Count')
- [TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader')
  - [#ctor(reader,tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(reader,path,dataType)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-DataType 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader.DataType')
  - [Path](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-Path 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader.Path')
  - [Reader](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-Reader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader.Reader')
- [TagValueReaderGeneric\`2](#T-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2')
  - [#ctor(reader,tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(reader,path,dataType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [DeserializeValue(serializedValue,aggregates)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-DeserializeValue-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates,`1@- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.DeserializeValue(NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates,`1@)')
  - [Read()](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.Read')
  - [Read(timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read-System-DateTimeOffset@- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.Read(System.DateTimeOffset@)')
  - [Read(aggregates)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read-`1@- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.Read(`1@)')
  - [Read(timestamp,aggregates)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read-System-DateTimeOffset@,`1@- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueReaderGeneric`2.Read(System.DateTimeOffset@,`1@)')
- [TagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter')
  - [#ctor(writer,tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(writer,path,dataType)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-DataType 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.DataType')
  - [Path](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-Path 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.Path')
  - [Write(serializedValue)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-Write-System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.Write(System.String)')
  - [Write(serializedValue,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-Write-System-String,System-DateTimeOffset- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.Write(System.String,System.DateTimeOffset)')
  - [WriteAsync(serializedValue)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-WriteAsync-System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.WriteAsync(System.String)')
  - [WriteAsync(serializedValue,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-WriteAsync-System-String,System-DateTimeOffset- 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter.WriteAsync(System.String,System.DateTimeOffset)')
- [TagValueWriterGeneric\`1](#T-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1')
  - [#ctor(writer,tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(writer,path,dataType)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [SerializeValue(value)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-SerializeValue-`0- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.SerializeValue(`0)')
  - [Write(value)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-Write-`0- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.Write(`0)')
  - [Write(value,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-Write-`0,System-DateTimeOffset- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.Write(`0,System.DateTimeOffset)')
  - [WriteAsync(value)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-WriteAsync-`0- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.WriteAsync(`0)')
  - [WriteAsync(value,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-WriteAsync-`0,System-DateTimeOffset- 'NationalInstruments.SystemLink.Clients.Tag.Core.TagValueWriterGeneric`1.WriteAsync(`0,System.DateTimeOffset)')
- [UInt64TagAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagAggregates')
  - [#ctor(count,min,max,mean)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates-#ctor-System-Int32,System-UInt64,System-UInt64,System-Double- 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagAggregates.#ctor(System.Int32,System.UInt64,System.UInt64,System.Double)')
  - [Max](#P-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates-Max 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagAggregates.Max')
  - [Min](#P-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates-Min 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagAggregates.Min')
- [UInt64TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [UInt64TagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader'></a>
## BoolTagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [Bool](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag's current and
aggregate values using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Bool](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a bool tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [Bool](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter'></a>
## BoolTagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to write a [Bool](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag's value
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Bool](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a bool tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [Bool](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader'></a>
## DateTimeTagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [DateTime](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag's current and
aggregate values using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [DateTime](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a DateTime tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [DateTime](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter'></a>
## DateTimeTagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to write a [DateTime](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag's value
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [DateTime](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a DateTime tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [DateTime](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates'></a>
## DoubleTagAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the aggregate values for [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double')
tags that have [CollectAggregates](Tag.md#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates-#ctor-System-Int32,System-Double,System-Double,System-Double-'></a>
### #ctor(count,min,max,mean) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times the tag's value has been written. |
| min | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The smallest value written to the tag. |
| max | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The largest value written to the tag. |
| mean | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The mean of all values written to the tag. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates-Max'></a>
### Max `property`

##### Summary

Gets the largest value written to the tag.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagAggregates-Min'></a>
### Min `property`

##### Summary

Gets the smallest value written to the tag.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader'></a>
## DoubleTagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag's current and
aggregate values using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a double tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter'></a>
## DoubleTagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to write a [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag's value
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a double tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [Double](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates'></a>
## Int32TagAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the aggregate values for [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32')
tags that have [CollectAggregates](Tag.md#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates-#ctor-System-Int32,System-Int32,System-Int32,System-Double-'></a>
### #ctor(count,min,max,mean) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times the tag's value has been written. |
| min | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The smallest value written to the tag. |
| max | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The largest value written to the tag. |
| mean | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The mean of all values written to the tag. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates-Max'></a>
### Max `property`

##### Summary

Gets the largest value written to the tag.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates-Min'></a>
### Min `property`

##### Summary

Gets the smallest value written to the tag.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader'></a>
## Int32TagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag's current and
aggregate values using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not an Int32 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter'></a>
## Int32TagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to write an [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag's value
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be an [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not an Int32 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [Int32](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1'></a>
## NonNumericTagValueReader\`1 `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Core

##### Summary

Represents the ability to read the value of a generic non-numeric tag
using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate
a value reader specific to the data type of the tag to read, such as
[BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-DeserializeValue-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates,NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates@-'></a>
### DeserializeValue() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-TryParseValue-System-String,`0@-'></a>
### TryParseValue(serializedValue,value) `method`

##### Summary

Parses a current or aggregate value of a tag after reading.

##### Returns

True if the value was parsed successfully, false if invalid.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |
| value | [\`0@](#T-`0@ '`0@') | On success, the parsed value. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-NumericTagAggregates'></a>
## NumericTagAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the aggregate values for a numeric tag type
that has [CollectAggregates](Tag.md#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-NumericTagAggregates-#ctor-System-Int32,System-Double-'></a>
### #ctor(count,mean) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times the tag's value has been written. |
| mean | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The mean of all values written to the tag. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-NumericTagAggregates-Mean'></a>
### Mean `property`

##### Summary

Gets the mean of all values written to the tag.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2'></a>
## NumericTagValueReader\`2 `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Core

##### Summary

Represents the ability to read the value of a generic numeric tag
using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate
a value reader specific to the data type of the tag to read, such as
[DoubleTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-CreateAggregates-System-Int32,`0,`0,System-Double-'></a>
### CreateAggregates(count,min,max,mean) `method`

##### Summary

Stores the parsed aggregate values for returning from the reader.

##### Returns

An instance containing the aggregate values.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times the tag's value has been written. |
| min | [\`0](#T-`0 '`0') | The smallest value written to the tag. |
| max | [\`0](#T-`0 '`0') | The largest value written to the tag. |
| mean | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The mean of all values written to the tag. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-DeserializeValue-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates,`1@-'></a>
### DeserializeValue() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-TryParseValue-System-String,`0@-'></a>
### TryParseValue(serializedValue,value) `method`

##### Summary

Parses a current or aggregate value of a tag after reading.

##### Returns

True if the value was parsed successfully, false if invalid.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |
| value | [\`0@](#T-`0@ '`0@') | On success, the parsed value. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates'></a>
## SerializedTagWithAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Core

##### Summary

Represents a generic tag value serialized to a string with optional
aggregate values also serialized to a string. Clients typically
do not interact with this instances of this class directly. Use a
[TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader') instead.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String-'></a>
### #ctor(path,type,value) `constructor`

##### Summary

Initializes an instance with value only.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag associated with the value. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-DateTimeOffset-'></a>
### #ctor(path,type,value,timestamp) `constructor`

##### Summary

Initializes an instance with value and timestamp.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag associated with the value. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |
| timestamp | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The timestamp associated with the value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-Int32},System-String,System-String,System-Nullable{System-Double}-'></a>
### #ctor(path,type,value,count,min,max,mean) `constructor`

##### Summary

Initializes an instance with value and aggregates.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag associated with the value. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |
| count | [System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int32}') | The number of times the tag has been written, or null if
the tag is not collecting aggregates. |
| min | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The minimum value of the tag serialized to a string, or null if
the tag is not collecting aggregates or the data type of the tag does not track a
minimum value. |
| max | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The maximum value of the tag serialized to a string, or null if
the tag is not collecting aggregates or the data type of the tag does not track a
maximum value. |
| mean | [System.Nullable{System.Double}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Double}') | The mean value of the tag, or null if the tag is not
collecting aggregates or the data type of the tag does not track a
mean value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-DateTimeOffset,System-Nullable{System-Int32},System-String,System-String,System-Nullable{System-Double}-'></a>
### #ctor(path,type,value,timestamp,count,min,max,mean) `constructor`

##### Summary

Initializes an instance with value, timestamp, and aggregates.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag associated with the value. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |
| timestamp | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The timestamp associated with the value. |
| count | [System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int32}') | The number of times the tag has been written, or null if
the tag is not collecting aggregates. |
| min | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The minimum value of the tag serialized to a string, or null if
the tag is not collecting aggregates or the data type of the tag does not track a
minimum value. |
| max | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The maximum value of the tag serialized to a string, or null if
the tag is not collecting aggregates or the data type of the tag does not track a
maximum value. |
| mean | [System.Nullable{System.Double}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Double}') | The average value of the tag, or null if the tag is not
collecting aggregates or the data type of the tag does not track a
mean value. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Count'></a>
### Count `property`

##### Summary

Gets the number of times the tag has been written, or null if the
tag is not collecting aggregates.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-DataType'></a>
### DataType `property`

##### Summary

Gets the type of the value that was serialized as a string.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Max'></a>
### Max `property`

##### Summary

Gets the maximum value of the tag serialized to a string, or null if
the tag is not collecting aggregates or the data type of the tag does
not track a maximum value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Mean'></a>
### Mean `property`

##### Summary

Gets the mean value of the tag, or null if the tag is not
collecting aggregates or the data type of the tag does not track a
mean value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Min'></a>
### Min `property`

##### Summary

Gets the minimum value of the tag serialized to a string, or null if
the tag is not collecting aggregates or the data type of the tag does
not track a minimum value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Path'></a>
### Path `property`

##### Summary

Gets the path of the tag associated with the value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Timestamp'></a>
### Timestamp `property`

##### Summary

Gets the timestamp associated with the value, if available.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-Value'></a>
### Value `property`

##### Summary

Gets the value of the tag serialized as a string.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader'></a>
## StringTagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [String](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag's current and
aggregate values using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [String](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a string tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [String](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter'></a>
## StringTagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to write a [String](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag's value
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [String](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a string tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [String](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates'></a>
## TagAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the aggregate values common to all tags that have
[CollectAggregates](Tag.md#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true. Some
tag data types have additional aggregates.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates-#ctor-System-Int32-'></a>
### #ctor(count) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times the tag's value has been written. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-TagAggregates-Count'></a>
### Count `property`

##### Summary

Gets the number of times the tag's value has been written.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader'></a>
## TagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the ability to read a single tag's value using
an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate a
value reader specific to the data type of the tag to read, such as
[BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-DataType'></a>
### DataType `property`

##### Summary

Gets the data type of the tag associated with the value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-Path'></a>
### Path `property`

##### Summary

Gets the path of the tag associated with the value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-Reader'></a>
### Reader `property`

##### Summary

Gets the underlying [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') for reading values.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2'></a>
## TagValueReaderGeneric\`2 `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Core

##### Summary

Represents the ability to read the value of a generic type of tag
using a [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate
a value reader specific to the data type of the tag to write, such as
[BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-DeserializeValue-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates,`1@-'></a>
### DeserializeValue(serializedValue,aggregates) `method`

##### Summary

Deserializes the current and aggregate values of a tag after reading.

##### Returns

The deserialized value of the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates](#T-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates 'NationalInstruments.SystemLink.Clients.Tag.Core.SerializedTagWithAggregates') | The serialized values. |
| aggregates | [\`1@](#T-`1@ '`1@') | Set to the deserialized aggregate values. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if `serializedValue` contains invalid data. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read'></a>
### Read() `method`

##### Summary

Reads the current value of the tag.

##### Returns

The value of the tag, or null if the tag exists but does not have a value.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read-System-DateTimeOffset@-'></a>
### Read(timestamp) `method`

##### Summary

Reads the current value of the tag.

##### Returns

The value of the tag, or null if the tag exists but does not have a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timestamp | [System.DateTimeOffset@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset@ 'System.DateTimeOffset@') | On success, set to the timestamp associated with the value,
or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset.MinValue 'System.DateTimeOffset.MinValue') if the tag exists but does not have a value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read-`1@-'></a>
### Read(aggregates) `method`

##### Summary

Reads the current and aggregate values of the tag.

##### Returns

The value of the tag, or null if the tag exists but does not have a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| aggregates | [\`1@](#T-`1@ '`1@') | On success, set to the tag's aggregate values, or null
if the tag exists but does not have a value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-Read-System-DateTimeOffset@,`1@-'></a>
### Read(timestamp,aggregates) `method`

##### Summary

Reads the current and aggregate values of the tag.

##### Returns

The value of the tag, or null if the tag exists but does not have a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timestamp | [System.DateTimeOffset@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset@ 'System.DateTimeOffset@') | On success, set to the timestamp associated with the value,
or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset.MinValue 'System.DateTimeOffset.MinValue') if the tag exists but does not have a value. |
| aggregates | [\`1@](#T-`1@ '`1@') | On success, set to the tag's aggregate values, or null
if the tag exists but does not have a value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter'></a>
## TagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the ability to write a single tag's value using
an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter'). This is an abstract class. Instantiate a
value writer specific to the data type of the tag to write, such as
[BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the written values. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag path to associate with the written values. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-DataType'></a>
### DataType `property`

##### Summary

Gets the data type of the tag associated with the value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-Path'></a>
### Path `property`

##### Summary

Gets the path of the tag associated with the value.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-Write-System-String-'></a>
### Write(serializedValue) `method`

##### Summary

Writes a value for the tag using an automatic timestamp.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag value to write, serialized as a string. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serializedValue` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-Write-System-String,System-DateTimeOffset-'></a>
### Write(serializedValue,timestamp) `method`

##### Summary

Writes a value for the tag with a custom timestamp. Clients should typically
use automatic timestamps instead. This overload enables submitting measurements
or forwarding values that already have timestamps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag value to write, serialized as a string. |
| timestamp | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The date and time associated with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serializedValue` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-WriteAsync-System-String-'></a>
### WriteAsync(serializedValue) `method`

##### Summary

Asynchronously writes a value for the tag using an automatic timestamp.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag value to write, serialized as a string. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serializedValue` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-WriteAsync-System-String,System-DateTimeOffset-'></a>
### WriteAsync(serializedValue,timestamp) `method`

##### Summary

Asynchronously writes a value for the tag with a custom timestamp. Clients should
typically use automatic timestamps instead. This overload enables submitting
measurements or forwarding values that already have timestamps.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializedValue | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag value to write, serialized as a string. |
| timestamp | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The date and time associated with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serializedValue` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1'></a>
## TagValueWriterGeneric\`1 `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Core

##### Summary

Represents the ability to write the value of a generic type of tag
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter'). This is an abstract class. Instantiate
a value writer specific to the data type of the tag to write, such as
[BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the written values. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag path to associate with the written values. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-SerializeValue-`0-'></a>
### SerializeValue(value) `method`

##### Summary

Serializes a tag value to a string for writing.

##### Returns

The serialized value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | The tag's value to serialize. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-Write-`0-'></a>
### Write(value) `method`

##### Summary

Writes a value for the tag using an automatic timestamp.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | The tag value to write. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-Write-`0,System-DateTimeOffset-'></a>
### Write(value,timestamp) `method`

##### Summary

Writes a value for the tag with a custom timestamp. Clients should typically
use automatic timestamps instead. This overload enables submitting
measurements or forwarding values that already have timestamps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | The tag value to write. |
| timestamp | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The date and time associated with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-WriteAsync-`0-'></a>
### WriteAsync(value) `method`

##### Summary

Asynchronously writes a value for the tag using an automatic timestamp.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | The tag value to write. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-WriteAsync-`0,System-DateTimeOffset-'></a>
### WriteAsync(value,timestamp) `method`

##### Summary

Asynchronously writes a value for the tag with a custom timestamp. Clients should
typically use automatic timestamps instead. This overload enables submitting
measurements or forwarding values that already have timestamps.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | The tag value to write. |
| timestamp | [System.DateTimeOffset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTimeOffset 'System.DateTimeOffset') | The date and time associated with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the underlying writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates'></a>
## UInt64TagAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the aggregate values for [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64')
tags that have [CollectAggregates](Tag.md#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates-#ctor-System-Int32,System-UInt64,System-UInt64,System-Double-'></a>
### #ctor(count,min,max,mean) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of times the tag's value has been written. |
| min | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The smallest value written to the tag. |
| max | [System.UInt64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt64 'System.UInt64') | The largest value written to the tag. |
| mean | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The mean of all values written to the tag. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates-Max'></a>
### Max `property`

##### Summary

Gets the largest value written to the tag.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagAggregates-Min'></a>
### Min `property`

##### Summary

Gets the smallest value written to the tag.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader'></a>
## UInt64TagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag's current and
aggregate values using an [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a UInt64 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter'></a>
## UInt64TagValueWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to write a [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag's value
using an [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a UInt64 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [UInt64](Tag.md#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](Tag.md#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |
