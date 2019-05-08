<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.Tag

## Contents

- [BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader')
  - [#ctor(reader,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(reader,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagReader,System.String)')
- [BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter')
  - [#ctor(writer,tag)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(writer,path)](#M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String- 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter.#ctor(NationalInstruments.SystemLink.Clients.Tag.ITagWriter,System.String)')
- [DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType')
  - [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool')
  - [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime')
  - [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double')
  - [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32')
  - [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String')
  - [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64')
  - [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown')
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
- [IAsyncTagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection')
  - [CurrentPage](#P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-CurrentPage 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.CurrentPage')
  - [TotalCount](#P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-TotalCount 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.TotalCount')
  - [MoveNextPageAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-MoveNextPageAsync 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.MoveNextPageAsync')
  - [ResetAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-ResetAsync 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.ResetAsync')
- [IBufferedTagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter')
  - [ClearBufferedWrites()](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-ClearBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.ClearBufferedWrites')
  - [SendBufferedWrites()](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
  - [SendBufferedWritesAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWritesAsync 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWritesAsync')
- [ITagManager](#T-NationalInstruments-SystemLink-Clients-Tag-ITagManager 'NationalInstruments.SystemLink.Clients.Tag.ITagManager')
  - [CreateSelection(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateSelection-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.CreateSelection(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [CreateWriter(bufferSize)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateWriter-System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.CreateWriter(System.Int32)')
  - [CreateWriter(maxBufferTime)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateWriter-System-TimeSpan- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.CreateWriter(System.TimeSpan)')
  - [CreateWriter(bufferSize,maxBufferTime)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateWriter-System-Int32,System-TimeSpan- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.CreateWriter(System.Int32,System.TimeSpan)')
  - [Delete(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Delete-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Delete(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [Delete(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Delete-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Delete(System.Collections.Generic.IEnumerable{System.String})')
  - [DeleteAsync(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-DeleteAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.DeleteAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [DeleteAsync(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-DeleteAsync-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.DeleteAsync(System.Collections.Generic.IEnumerable{System.String})')
  - [Open(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Open(System.String[])')
  - [Open(path)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Open(System.String)')
  - [Open(path,type)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Open(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [Open(path,type,create)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Open(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.Boolean)')
  - [OpenAsync(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.OpenAsync(System.String[])')
  - [OpenAsync(path)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.OpenAsync(System.String)')
  - [OpenAsync(path,type)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.OpenAsync(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [OpenAsync(path,type,create)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.OpenAsync(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.Boolean)')
  - [Query(skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Query(System.Int32,System.Int32)')
  - [Query(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Query(System.Collections.Generic.IEnumerable{System.String})')
  - [Query(paths,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Query(System.Collections.Generic.IEnumerable{System.String},System.Int32,System.Int32)')
  - [Query(paths,keywords,properties)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Query(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})')
  - [Query(paths,keywords,properties,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Query(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Int32,System.Int32)')
  - [QueryAsync(skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.QueryAsync(System.Int32,System.Int32)')
  - [QueryAsync(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String})')
  - [QueryAsync(paths,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String},System.Int32,System.Int32)')
  - [QueryAsync(paths,keywords,properties)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})')
  - [QueryAsync(paths,keywords,properties,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Int32,System.Int32)')
  - [Refresh(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Refresh-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Refresh(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [RefreshAsync(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-RefreshAsync-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.RefreshAsync(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [Update(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Update(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [Update(updates)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Update(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate})')
  - [UpdateAsync(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.UpdateAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [UpdateAsync(updates)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.UpdateAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate})')
- [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection')
  - [TotalCount](#P-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection-TotalCount 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection.TotalCount')
- [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader')
  - [Read(path,includeTimestamp,includeAggregates)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagReader-Read-System-String,System-Boolean,System-Boolean- 'NationalInstruments.SystemLink.Clients.Tag.ITagReader.Read(System.String,System.Boolean,System.Boolean)')
  - [ReadAsync(path,includeTimestamp,includeAggregates)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagReader-ReadAsync-System-String,System-Boolean,System-Boolean- 'NationalInstruments.SystemLink.Clients.Tag.ITagReader.ReadAsync(System.String,System.Boolean,System.Boolean)')
- [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection')
  - [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata')
  - [Paths](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Paths 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Paths')
  - [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values')
  - [AddTags(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-AddTags-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.AddTags(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [ClearTags()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-ClearTags 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.ClearTags')
  - [Close()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Close 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Close')
  - [CloseAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CloseAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.CloseAsync')
  - [CreateSubscription()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscription 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.CreateSubscription')
  - [CreateSubscription(updateInterval)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscription-System-TimeSpan- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.CreateSubscription(System.TimeSpan)')
  - [CreateSubscriptionAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscriptionAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.CreateSubscriptionAsync')
  - [CreateSubscriptionAsync(updateInterval)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscriptionAsync-System-TimeSpan- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.CreateSubscriptionAsync(System.TimeSpan)')
  - [DeleteTagsFromServer()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-DeleteTagsFromServer 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.DeleteTagsFromServer')
  - [DeleteTagsFromServerAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-DeleteTagsFromServerAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.DeleteTagsFromServerAsync')
  - [OpenTags(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-OpenTags-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.OpenTags(System.String[])')
  - [Refresh()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Refresh 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Refresh')
  - [RefreshAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshAsync')
  - [RefreshMetadata()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata')
  - [RefreshMetadataAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadataAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadataAsync')
  - [RefreshValues()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues')
  - [RefreshValuesAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValuesAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValuesAsync')
  - [RemoveTags(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RemoveTags-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RemoveTags(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [RemoveTags(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RemoveTags-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RemoveTags(System.String[])')
  - [ResetAggregates()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-ResetAggregates 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.ResetAggregates')
  - [ResetAggregatesAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-ResetAggregatesAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.ResetAggregatesAsync')
- [ITagSubscription](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription 'NationalInstruments.SystemLink.Clients.Tag.ITagSubscription')
  - [Close()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription-Close 'NationalInstruments.SystemLink.Clients.Tag.ITagSubscription.Close')
  - [CloseAsync()](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription-CloseAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSubscription.CloseAsync')
- [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter')
  - [Write(path,type,value,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-Write-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}- 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter.Write(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.Nullable{System.DateTimeOffset})')
  - [WriteAsync(path,type,value,timestamp)](#M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-WriteAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}- 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter.WriteAsync(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.Nullable{System.DateTimeOffset})')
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
- [RetentionType](#T-NationalInstruments-SystemLink-Clients-Tag-RetentionType 'NationalInstruments.SystemLink.Clients.Tag.RetentionType')
  - [Count](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Count 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.Count')
  - [Duration](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Duration 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.Duration')
  - [Invalid](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Invalid 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.Invalid')
  - [None](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-None 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.None')
  - [Permanent](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Permanent 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.Permanent')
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
- [TagChangedEventArgs](#T-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs')
  - [#ctor(tag)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [#ctor(tag,reader)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader)')
  - [#ctor(tag,reader)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader)')
  - [#ctor(tag,reader)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader)')
  - [#ctor(tag,reader)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader)')
  - [#ctor(tag,reader)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader)')
  - [#ctor(tag,reader)](#M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader- 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader)')
  - [BoolValue](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-BoolValue 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.BoolValue')
  - [DateTimeValue](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-DateTimeValue 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.DateTimeValue')
  - [DoubleValue](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-DoubleValue 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.DoubleValue')
  - [Int32Value](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-Int32Value 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.Int32Value')
  - [StringValue](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-StringValue 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.StringValue')
  - [Tag](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-Tag 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.Tag')
  - [UInt64Value](#P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-UInt64Value 'NationalInstruments.SystemLink.Clients.Tag.TagChangedEventArgs.UInt64Value')
- [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData')
  - [#ctor(path)](#M-NationalInstruments-SystemLink-Clients-Tag-TagData-#ctor-System-String- 'NationalInstruments.SystemLink.Clients.Tag.TagData.#ctor(System.String)')
  - [#ctor(path,type)](#M-NationalInstruments-SystemLink-Clients-Tag-TagData-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.TagData.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [#ctor(path,type,keywords,properties)](#M-NationalInstruments-SystemLink-Clients-Tag-TagData-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagData.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IDictionary{System.String,System.String})')
  - [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates')
  - [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagData.DataType')
  - [Keywords](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Keywords 'NationalInstruments.SystemLink.Clients.Tag.TagData.Keywords')
  - [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path')
  - [Properties](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Properties 'NationalInstruments.SystemLink.Clients.Tag.TagData.Properties')
  - [RetentionCount](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionCount 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionCount')
  - [RetentionDays](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionDays 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionDays')
  - [RetentionType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionType 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionType')
  - [CopyRetentionProperties(destination)](#M-NationalInstruments-SystemLink-Clients-Tag-TagData-CopyRetentionProperties-System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagData.CopyRetentionProperties(System.Collections.Generic.IDictionary{System.String,System.String})')
  - [ReplaceKeywords(keywords)](#M-NationalInstruments-SystemLink-Clients-Tag-TagData-ReplaceKeywords-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagData.ReplaceKeywords(System.Collections.Generic.IEnumerable{System.String})')
  - [ReplaceProperties(properties)](#M-NationalInstruments-SystemLink-Clients-Tag-TagData-ReplaceProperties-System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagData.ReplaceProperties(System.Collections.Generic.IDictionary{System.String,System.String})')
- [TagDataExtensions](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions 'NationalInstruments.SystemLink.Clients.Tag.TagDataExtensions')
  - [ClearRetention(tag)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-ClearRetention-NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.TagDataExtensions.ClearRetention(NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [SetRetentionCount(tag,count)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-SetRetentionCount-NationalInstruments-SystemLink-Clients-Tag-TagData,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagDataExtensions.SetRetentionCount(NationalInstruments.SystemLink.Clients.Tag.TagData,System.Int32)')
  - [SetRetentionDays(tag,days)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-SetRetentionDays-NationalInstruments-SystemLink-Clients-Tag-TagData,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagDataExtensions.SetRetentionDays(NationalInstruments.SystemLink.Clients.Tag.TagData,System.Int32)')
  - [ValidatePath(tag)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-ValidatePath-NationalInstruments-SystemLink-Clients-Tag-TagData- 'NationalInstruments.SystemLink.Clients.Tag.TagDataExtensions.ValidatePath(NationalInstruments.SystemLink.Clients.Tag.TagData)')
  - [ValidateType(tag,requiredType)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-ValidateType-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.TagDataExtensions.ValidateType(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.DataType)')
- [TagDataUpdate](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate')
  - [#ctor(data,fields)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields- 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.#ctor(NationalInstruments.SystemLink.Clients.Tag.TagData,NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields)')
  - [#ctor(path,dataType,keywords,properties)](#M-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Collections-Generic-IReadOnlyCollection{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.#ctor(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.Collections.Generic.IReadOnlyCollection{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})')
  - [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.CollectAggregates')
  - [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.DataType')
  - [Keywords](#P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-Keywords 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.Keywords')
  - [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-Path 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.Path')
  - [Properties](#P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-Properties 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate.Properties')
- [TagManager](#T-NationalInstruments-SystemLink-Clients-Tag-TagManager 'NationalInstruments.SystemLink.Clients.Tag.TagManager')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-#ctor 'NationalInstruments.SystemLink.Clients.Tag.TagManager.#ctor')
  - [#ctor(configuration)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-#ctor-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.#ctor(NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration)')
  - [CreateSelection(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateSelection-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.CreateSelection(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [CreateWriter(bufferSize)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateWriter-System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.CreateWriter(System.Int32)')
  - [CreateWriter(maxBufferTime)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateWriter-System-TimeSpan- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.CreateWriter(System.TimeSpan)')
  - [CreateWriter(bufferSize,maxBufferTime)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateWriter-System-Int32,System-TimeSpan- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.CreateWriter(System.Int32,System.TimeSpan)')
  - [Delete(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Delete-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Delete(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [Delete(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Delete-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Delete(System.Collections.Generic.IEnumerable{System.String})')
  - [DeleteAsync(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-DeleteAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.DeleteAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [DeleteAsync(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-DeleteAsync-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.DeleteAsync(System.Collections.Generic.IEnumerable{System.String})')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Dispose 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Dispose')
  - [Open(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Open(System.String[])')
  - [Open(path)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Open(System.String)')
  - [Open(path,type)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Open(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [Open(path,type,create)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Open(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.Boolean)')
  - [OpenAsync(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.OpenAsync(System.String[])')
  - [OpenAsync(path)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.OpenAsync(System.String)')
  - [OpenAsync(path,type)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.OpenAsync(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType)')
  - [OpenAsync(path,type,create)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.OpenAsync(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.Boolean)')
  - [Query(skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Query(System.Int32,System.Int32)')
  - [Query(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Query(System.Collections.Generic.IEnumerable{System.String})')
  - [Query(paths,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Query(System.Collections.Generic.IEnumerable{System.String},System.Int32,System.Int32)')
  - [Query(paths,keywords,properties)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Query(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})')
  - [Query(paths,keywords,properties,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Query(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Int32,System.Int32)')
  - [QueryAsync(skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.QueryAsync(System.Int32,System.Int32)')
  - [QueryAsync(paths)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String})')
  - [QueryAsync(paths,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String},System.Int32,System.Int32)')
  - [QueryAsync(paths,keywords,properties)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})')
  - [QueryAsync(paths,keywords,properties,skip,take)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.QueryAsync(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Int32,System.Int32)')
  - [Refresh(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Refresh-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Refresh(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [RefreshAsync(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-RefreshAsync-NationalInstruments-SystemLink-Clients-Tag-TagData[]- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.RefreshAsync(NationalInstruments.SystemLink.Clients.Tag.TagData[])')
  - [Update(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Update(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [Update(updates)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.Update(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate})')
  - [UpdateAsync(tags)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.UpdateAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
  - [UpdateAsync(updates)](#M-NationalInstruments-SystemLink-Clients-Tag-TagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}- 'NationalInstruments.SystemLink.Clients.Tag.TagManager.UpdateAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate})')
- [TagPathUtilities](#T-NationalInstruments-SystemLink-Clients-Tag-TagPathUtilities 'NationalInstruments.SystemLink.Clients.Tag.TagPathUtilities')
  - [Validate(path)](#M-NationalInstruments-SystemLink-Clients-Tag-TagPathUtilities-Validate-System-String- 'NationalInstruments.SystemLink.Clients.Tag.TagPathUtilities.Validate(System.String)')
  - [ValidateQuery(path)](#M-NationalInstruments-SystemLink-Clients-Tag-TagPathUtilities-ValidateQuery-System-String- 'NationalInstruments.SystemLink.Clients.Tag.TagPathUtilities.ValidateQuery(System.String)')
- [TagUpdateFields](#T-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields')
  - [All](#F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-All 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields.All')
  - [CollectAggregates](#F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields.CollectAggregates')
  - [Keywords](#F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-Keywords 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields.Keywords')
  - [Properties](#F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-Properties 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields.Properties')
  - [Retention](#F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-Retention 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields.Retention')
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

Wraps the ability to read a [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag's current and
aggregate values using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a bool tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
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

Wraps the ability to write a [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag's value
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a bool tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-DataType'></a>
## DataType `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents the different data types for a SystemLink tag.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool'></a>
### Bool `constants`

##### Summary

A boolean tag. Bool tags support collecting aggregate values for
the count.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime'></a>
### DateTime `constants`

##### Summary

A date and time tag that stores values in UTC ISO 8601 format.
DateTime tags support collecting aggregate values for the count.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double'></a>
### Double `constants`

##### Summary

A 64-bit floating-point tag following the IEEE standard.
Double tags support collecting aggregate values for the min, max,
mean, and count.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32'></a>
### Int32 `constants`

##### Summary

A 32-bit signed integer tag. Int32 tags support collecting
aggregate values for the min, max, mean, and count. The mean is
represented as a double.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-String'></a>
### String `constants`

##### Summary

A string tag for arbitrary values. String tags support collecting
aggregate values for the count.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64'></a>
### UInt64 `constants`

##### Summary

A 64-bit unsigned integer tag. UInt64 tags support collecting
aggregate values for the min, max, mean, and count. The mean is
represented as a double value and will truncate large values.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown'></a>
### Unknown `constants`

##### Summary

An unknown or invalid data type. Not a valid input to API calls,
but used to represent tags whose data type isn't recognized.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader'></a>
## DateTimeTagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Wraps the ability to read a [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag's current and
aggregate values using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a DateTime tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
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

Wraps the ability to write a [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag's value
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a DateTime tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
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

Represents the aggregate values for [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double')
tags that have [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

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

Wraps the ability to read a [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag's current and
aggregate values using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a double tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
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

Wraps the ability to write a [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag's value
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a double tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection'></a>
## IAsyncTagQueryResultCollection `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents a paginated list of tags returned by an asynchronous query.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-CurrentPage'></a>
### CurrentPage `property`

##### Summary

Gets the current page of tag results that were last retrieved from
the server, or null if there are no more results.
Use [MoveNextPageAsync](#M-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-MoveNextPageAsync 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.MoveNextPageAsync') to get the next page of results.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-TotalCount'></a>
### TotalCount `property`

##### Summary

Gets the total number of tags matched by the query at the time
the query was made.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-MoveNextPageAsync'></a>
### MoveNextPageAsync() `method`

##### Summary

Asynchronously retrieves the next page of query results from the server,
returning them and updating [CurrentPage](#P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-CurrentPage 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.CurrentPage').
Does nothing if the last page has already been retrieved.
Use [ResetAsync](#M-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-ResetAsync 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.ResetAsync') to start again from the first page.

##### Returns

A task representing the asynchronous operation.
On success, contains the next page of results, or null if there are no more results.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-ResetAsync'></a>
### ResetAsync() `method`

##### Summary

Asynchronously queries the server for a fresh set of results, returning
the first page and updating [CurrentPage](#P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-CurrentPage 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.CurrentPage') and [TotalCount](#P-NationalInstruments-SystemLink-Clients-Tag-IAsyncTagQueryResultCollection-TotalCount 'NationalInstruments.SystemLink.Clients.Tag.IAsyncTagQueryResultCollection.TotalCount').

##### Returns

A task representing the asynchronous operation.
On success, contains the first page of results, or null if there are no results.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter'></a>
## IBufferedTagWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') that buffers tag writes instead of
sending them immediately. Writes that utilize automatic timestamps are
based on the system time when buffered. Implementations may provide
automatic sending of buffered writes based on different conditions.
Unsent writes are discarded when the instance is disposed.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-ClearBufferedWrites'></a>
### ClearBufferedWrites() `method`

##### Summary

Clears any pending writes from [Write](#M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-Write-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}- 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter.Write(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.Nullable{System.DateTimeOffset})').

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the writer has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites'></a>
### SendBufferedWrites() `method`

##### Summary

Writes all of the pending writes from [Write](#M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-Write-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}- 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter.Write(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.Nullable{System.DateTimeOffset})')
to the server. Does nothing if there are no pending writes.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWritesAsync'></a>
### SendBufferedWritesAsync() `method`

##### Summary

Asynchronously writes all of the pending writes from
[Write](#M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-Write-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}- 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter.Write(System.String,NationalInstruments.SystemLink.Clients.Tag.DataType,System.String,System.Nullable{System.DateTimeOffset})') to the
server. Does nothing if there are no pending writes.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-ITagManager'></a>
## ITagManager `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents common ways to create, read, and query SystemLink tags for
a specific server connection.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateSelection-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### CreateSelection(tags) `method`

##### Summary

Creates an [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection') that initially contains the
given `tags` without retrieving any additional
data from the server.

##### Returns

The created selection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to include in the selection. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given `tags` is null or has an invalid path. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` contains duplicate tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateWriter-System-Int32-'></a>
### CreateWriter(bufferSize) `method`

##### Summary

Creates a tag writer that buffers tag values until [SendBufferedWrites](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
is called or until `bufferSize` writes have been buffered,
at which point the writes will be sent automatically.

##### Returns

The created writer. Dispose of the writer to free resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of tag writes to buffer before
automatically sending them to the server. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `bufferSize` is less than one. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateWriter-System-TimeSpan-'></a>
### CreateWriter(maxBufferTime) `method`

##### Summary

Creates a tag writer that buffers tag values until [SendBufferedWrites](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
is called or until `maxBufferTime` time has past since
buffering a value, at which point the writes will be sent automatically.

##### Returns

The created writer. Dispose of the writer to free resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxBufferTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The amount of time before writes are sent. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `maxBufferTime` is less than one millisecond. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-CreateWriter-System-Int32,System-TimeSpan-'></a>
### CreateWriter(bufferSize,maxBufferTime) `method`

##### Summary

Creates a tag writer that buffers tag values until [SendBufferedWrites](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
is called, `bufferSize` writes have been buffered,
or `maxBufferTime` time has past since buffering a
value, at which point the writes will be sent automatically.

##### Returns

The created writer. Dispose of the writer to free resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of tag writes to buffer before
automatically sending them to the server. |
| maxBufferTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The amount of time before writes are sent. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `bufferSize` is less than one. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `maxBufferTime` is less than one millisecond. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Delete-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### Delete(tags) `method`

##### Summary

Deletes one or more tags from the server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` contains null tags or ones with invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Delete-System-Collections-Generic-IEnumerable{System-String}-'></a>
### Delete(paths) `method`

##### Summary

Deletes one or more tags from the server by path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The paths of the tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-DeleteAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### DeleteAsync(tags) `method`

##### Summary

Asynchronously deletes one or more tags from the server.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` contains null tags or ones with invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-DeleteAsync-System-Collections-Generic-IEnumerable{System-String}-'></a>
### DeleteAsync(paths) `method`

##### Summary

Asynchronously deletes one or more tags from the server by path.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The paths of the tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String[]-'></a>
### Open(paths) `method`

##### Summary

Queries the server for the metadata for the given tag `paths`
and returns the results in an [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection').

##### Returns

The created selection with [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') containing the metadata.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The paths of the tags to include in the selection. May
include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given `paths` is null or invalid. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains duplicate paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String-'></a>
### Open(path) `method`

##### Summary

Queries the server for the metadata of an existing tag.
The call fails if the tag doesn't exist.

##### Returns

Information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### Open(path,type) `method`

##### Summary

Queries the server for the metadata of a tag, creating it if it doesn't
already exist. The call fails if the tag already exists as a different
type than specified.

##### Returns

Information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean-'></a>
### Open(path,type,create) `method`

##### Summary

Queries the server for the metadata of a tag, optionally creating
it if it doesn't already exist. The call fails if the tag already
exists as a different type than specified or if it doesn't
exist and `create` is false.

##### Returns

Information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |
| create | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to create the tag if it doesn't already exist, false to fail if it doesn't exist. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String[]-'></a>
### OpenAsync(paths) `method`

##### Summary

Asynchronously queries the server for the metadata for the given tag
`paths` and returns the results in an [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection').

##### Returns

A task representing the asynchronous operation. On success, contains the created selection
with [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') containing the metadata.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The paths of the tags to include in the selection. May
include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given `paths` is null or invalid. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains duplicate paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String-'></a>
### OpenAsync(path) `method`

##### Summary

Asynchronously queries the server for the metadata of an existing tag.
The call fails if the tag doesn't exist.

##### Returns

A task representing the asynchronous operation. On success, contains information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### OpenAsync(path,type) `method`

##### Summary

Asynchronously queries the server for the metadata of a tag, creating
it if it doesn't already exist. The call fails if the tag already
exists as a different type than specified.

##### Returns

A task representing the asynchronous operation. On success, contains information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean-'></a>
### OpenAsync(path,type,create) `method`

##### Summary

Asynchronously queries the server for the metadata of a tag, optionally
creating it if it doesn't already exist. The call fails
if the tag already exists as a different type than specified or if
it doesn't exist and `create` is false.

##### Returns

A task representing the asynchronous operation. On success, contains information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |
| create | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to create the tag if it doesn't already exist, false to fail if it doesn't exist. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Int32,System-Int32-'></a>
### Query(skip,take) `method`

##### Summary

Queries the server for available tags.

##### Returns

An [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String}-'></a>
### Query(paths) `method`

##### Summary

Queries the server for available tags matching the given paths.

##### Returns

An [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32-'></a>
### Query(paths,skip,take) `method`

##### Summary

Queries the server for available tags matching the given paths.

##### Returns

An [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}-'></a>
### Query(paths,keywords,properties) `method`

##### Summary

Queries the server for available tags matching the given criteria.

##### Returns

An [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32-'></a>
### Query(paths,keywords,properties,skip,take) `method`

##### Summary

Queries the server for available tags matching the given criteria.

##### Returns

An [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Int32,System-Int32-'></a>
### QueryAsync(skip,take) `method`

##### Summary

Asynchronously queries the server for available tags.

##### Returns

A task representing the asynchronous operation. On success, contains
an [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String}-'></a>
### QueryAsync(paths) `method`

##### Summary

Asynchronously queries the server for available tags matching the given paths.

##### Returns

A task representing the asynchronous operation. On success, contains
an [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32-'></a>
### QueryAsync(paths,skip,take) `method`

##### Summary

Asynchronously queries the server for available tags matching the given paths.

##### Returns

A task representing the asynchronous operation. On success, contains
an [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}-'></a>
### QueryAsync(paths,keywords,properties) `method`

##### Summary

Asynchronously queries the server for available tags matching the given criteria.

##### Returns

A task representing the asynchronous operation. On success, contains
an [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32-'></a>
### QueryAsync(paths,keywords,properties,skip,take) `method`

##### Summary

Asynchronously queries the server for available tags matching the given criteria.

##### Returns

A task representing the asynchronous operation. On success, contains
an [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Refresh-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### Refresh(tags) `method`

##### Summary

Populates the given `tags` with the latest metadata
from the server. Only the [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path') needs to be
initialized. Tags that don't exist on the server will have their
[DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagData.DataType') set to [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to refresh. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any `tags` are null or have invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-RefreshAsync-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### RefreshAsync(tags) `method`

##### Summary

Asynchronously populates the given `tags` with
the latest metadata from the server. Only the [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path')
needs to be initialized. Tags that don't exist on the server
will have their [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagData.DataType') set to [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown').

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to refresh. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any `tags` are null or have invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### Update(tags) `method`

##### Summary

Updates the metadata of one or more tags on the server, replacing
any existing metadata and creating tags that don't exist. The call
fails if any of the tags already exist as a different data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}-'></a>
### Update(updates) `method`

##### Summary

Updates the metadata of one or more tags on the server, creating
tags that don't exist and merging existing keywords, properties,
and settings specified in the [TagDataUpdate](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate') for tags
that already exist. The call fails if any of the tags already exist
as a different data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| updates | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}') | The tag metadata updates to send. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `updates` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `updates` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### UpdateAsync(tags) `method`

##### Summary

Asynchronously updates the metadata of one or more tags on the server,
replacing any existing metadata and creating tags that don't exist.
The call fails if any of the tags already exist as a different data type.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}-'></a>
### UpdateAsync(updates) `method`

##### Summary

Asynchronously updates the metadata of one or more tags on the server,
creating tags that don't exist and merging existing keywords,
properties, and settings specified in the [TagDataUpdate](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate')
for tags that already exist. The call fails if any of the tags already
exist as a different data type.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| updates | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}') | The tag metadata updates to send. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `updates` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `updates` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection'></a>
## ITagQueryResultCollection `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents a paginated list of tags returned by a query.
Iterating over the collection makes additional server requests to
retrieve pages after the first.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection-TotalCount'></a>
### TotalCount `property`

##### Summary

Gets the total number of tags matched by the query at the time
the query was made.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-ITagReader'></a>
## ITagReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Provides an interface for reading the current and aggregate values
of a single SystemLink tag. Clients do not typically call methods
on this interface directly and instead pass it during construction
of a [TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader') such as [BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagReader-Read-System-String,System-Boolean,System-Boolean-'></a>
### Read(path,includeTimestamp,includeAggregates) `method`

##### Summary

Retrieves the current value of the tag with the given `path`
from the server. Optionally retrieves the aggregate values as well. The tag
must exist. Clients do not typically call this method directly. Use a
[TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader') instead.

##### Returns

The value serialized as a string, or null if the tag exists but doesn't have a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to read. |
| includeTimestamp | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to include the timestamp associated with the value in the result. |
| includeAggregates | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to include the tag's aggregate values in the result if the
tag is set to [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates'). |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagReader-ReadAsync-System-String,System-Boolean,System-Boolean-'></a>
### ReadAsync(path,includeTimestamp,includeAggregates) `method`

##### Summary

Asynchronously retrieves the current value of the tag with the given
`path` from the server. Optionally retrieves the aggregate
values as well. The tag must exist. Clients do not typically call this
method directly. Use a [TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader') instead.

##### Returns

The value serialized as a string, or null if the tag exists but doesn't have a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to read. |
| includeTimestamp | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to include the timestamp associated with the value in the result. |
| includeAggregates | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to include the tag's aggregate values in the result if the
tag is set to [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates'). |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection'></a>
## ITagSelection `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents a set of tags that can be read, written, or deleted together.
Tags may be specified using glob-style wildcards to include multiple tags
with a common path. [Dispose](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IDisposable.Dispose 'System.IDisposable.Dispose') or [Close](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Close 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Close')
the selection to free resources. Tag reads are buffered, and the latest values are
only retrieved on first read or by calling [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues').
Reads for tags that aren't in the selection return null, even if the tag
exists on the server.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata'></a>
### Metadata `property`

##### Summary

Gets the most recently retrieved metadata for tags in the selection,
indexed by [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path'). Tags in the selection that
do not exist on the server will not appear in the collection. Call
[RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata') to update the data contained in the collection.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Paths'></a>
### Paths `property`

##### Summary

Gets the paths of all tags in the selection, including those that
do not exist on the server. When using wildcards, the original paths
with the wildcards are included in the list, not the paths matched
by the wildcards.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values'></a>
### Values `property`

##### Summary

Gets a [TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader') for reading the most recently
retrieved value for tags in the selection, indexed by [Path](#P-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-Path 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueReader.Path').
Tags in the selection that do not exist on the server will not
appear in the collection. Readers for tags without values on the server
will return null when read. Call [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') to
update the values returned by the readers in the collection.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-AddTags-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### AddTags(tags) `method`

##### Summary

Adds one or more tags to the selection. Tags that are already in the
selection are ignored. The tags as given are immediately available in
the [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') collection. Use [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata') to
get the latest data for the tags. The tags will be available in the
[Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') collection but won't have latest a latest value
until [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') is called.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to add to the selection. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given tags are null or have an invalid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-ClearTags'></a>
### ClearTags() `method`

##### Summary

Removes all tags from the selection.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Close'></a>
### Close() `method`

##### Summary

Cleans up server resources associated with the selection.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CloseAsync'></a>
### CloseAsync() `method`

##### Summary

Asynchronously cleans up server resources associated with the selection.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscription'></a>
### CreateSubscription() `method`

##### Summary

Subscribes to receive events when tags in the selection are written to
using a default update interval.
Closing, adding tags, or removing tags from the selection will not
affect previously created subscriptions.

##### Returns

The created subscription.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscription-System-TimeSpan-'></a>
### CreateSubscription(updateInterval) `method`

##### Summary

Subscribes to receive events when tags in the selection are written to
using the specified update interval.
Closing, adding tags, or removing tags from the selection will not
affect previously created subscriptions.

##### Returns

The created subscription.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| updateInterval | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | How often to receive tag updates notifications
from the server. Depending on the [ITagManager](#T-NationalInstruments-SystemLink-Clients-Tag-ITagManager 'NationalInstruments.SystemLink.Clients.Tag.ITagManager') implementation
in use, this may involve polling the server or have a minimum value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `updateInterval` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscriptionAsync'></a>
### CreateSubscriptionAsync() `method`

##### Summary

Asynchronously subscribes to receive events when tags in the selection are written to
using a default update interval.
Closing, adding tags, or removing tags from the selection will not
affect previously created subscriptions.

##### Returns

A task representing the asynchronous operation. On success, contains the created subscription.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-CreateSubscriptionAsync-System-TimeSpan-'></a>
### CreateSubscriptionAsync(updateInterval) `method`

##### Summary

Asynchronously subscribes to receive events when tags in the selection are written to
using the specified update interval.
Closing, adding tags, or removing tags from the selection will not
affect previously created subscriptions.

##### Returns

A task representing the asynchronous operation. On success, contains the created subscription.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| updateInterval | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | How often to receive tag updates notifications
from the server. Depending on the [ITagManager](#T-NationalInstruments-SystemLink-Clients-Tag-ITagManager 'NationalInstruments.SystemLink.Clients.Tag.ITagManager') implementation
in use, this may involve polling the server or have a minimum value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `updateInterval` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-DeleteTagsFromServer'></a>
### DeleteTagsFromServer() `method`

##### Summary

Deletes all tags in the selection from the server. The tags are
not removed from the selection but are removed from [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata')
and [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values'). If any of the tags are recreated, a call to
[RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata') will restore them in the collection of tags.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-DeleteTagsFromServerAsync'></a>
### DeleteTagsFromServerAsync() `method`

##### Summary

Asynchronously deletes all tags in the selection from the server. The tags are
not removed from the selection but are removed from [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata')
and [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values'). If any of the tags are recreated, a call to
[RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata') will restore them in the collection of tags.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-OpenTags-System-String[]-'></a>
### OpenTags(paths) `method`

##### Summary

Adds one or more tags to the selection by path. Tags that are
already in the selection are ignored. The tags will not be available
in the [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') collection until [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata')
is called or the [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') collection until
[RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') is called.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The tag paths to add to the selection. May include
glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given paths are null or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Refresh'></a>
### Refresh() `method`

##### Summary

Refreshes both [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') and current values for all tags in the selection,
updating [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') and [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') accordingly.
Call [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata') or [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') to only partially refresh.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshAsync'></a>
### RefreshAsync() `method`

##### Summary

Asynchronously refreshes both the [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') and current values for all tags in the
selection, updating [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') and [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') accordingly.
Call [RefreshMetadataAsync](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadataAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadataAsync') or [RefreshValuesAsync](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValuesAsync 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValuesAsync') to only
partially refresh.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata'></a>
### RefreshMetadata() `method`

##### Summary

Refreshes the [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') for all tags in the selection, updating
[Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') accordingly. [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') will also be updated
with new and removed tags, but those readers will continue to return
previously available values until [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') is called.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadataAsync'></a>
### RefreshMetadataAsync() `method`

##### Summary

Asynchronously refreshes the [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') for all tags in the selection,
updating [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') accordingly. [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') will also be
updated with new and removed tags, but those readers will continue to return
previously available values until [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') is called.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues'></a>
### RefreshValues() `method`

##### Summary

Refreshes the current value of tags in the selection returned by the readers
in the [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') collection. Readers will return null for tags that
no longer exist on the server or exist but haven't yet been written to. New
readers will be added to the collection for tags that have values but have not
yet been added to [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') by a call to [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata').

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValuesAsync'></a>
### RefreshValuesAsync() `method`

##### Summary

Asynchronously refreshes the current value of tags in the selection returned
by the readers in the [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') collection. Readers will return
null for tags that no longer exist on the server, or exist but haven't yet
been written to. New readers will be added to the collection for tags that
have values but have not yet been added to [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') by a
call to [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata').

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RemoveTags-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### RemoveTags(tags) `method`

##### Summary

Removes one or more tags from the selection. The tags are not removed
from the [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') and [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values') collections until
the next [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata'). Tags not in the selection
are ignored. Tags included in the selection via a path with wildcards
can only be removed by including the wildcards in a call to
[RemoveTags](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RemoveTags-System-String[]- 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RemoveTags(System.String[])'). Tags matched by one or more
wildcard paths remain in the selection until all of the paths are removed.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to remove from the selection. Only the
tag's [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path') is used. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given tags are null or have an invalid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RemoveTags-System-String[]-'></a>
### RemoveTags(paths) `method`

##### Summary

Removes one or more tag paths from the selection. The tags are
not removed from the [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') and [Values](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Values 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Values')
collections until the next [RefreshMetadata](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshMetadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshMetadata'). Tags not in the
selection are ignored. Tags included in the selection via a path
with wildcards can only be removed by including the wildcards
in `paths`. Tags matched by multiple wildcard
paths remain in the selection until all of the paths are removed.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The paths of the tags to remove from the selection. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given paths are null or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-ResetAggregates'></a>
### ResetAggregates() `method`

##### Summary

Resets tag value aggregates on the server for all tags in the selection.
Tag historical values are not modified. Has no effect on tags that are
not set to [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates').
Use [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') to retrieve the new aggregates.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-ResetAggregatesAsync'></a>
### ResetAggregatesAsync() `method`

##### Summary

Asynchronously resets tag value aggregates on the server for all tags in the selection.
Tag historical values are not modified. Has no effect on tags that are
not set to [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates').
Use [RefreshValues](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-RefreshValues 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.RefreshValues') to retrieve the new aggregates.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the selection has been closed or disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription'></a>
## ITagSubscription `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents a subscription for changes to one or more tags' values.
[Dispose](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IDisposable.Dispose 'System.IDisposable.Dispose') or [Close](#M-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription-Close 'NationalInstruments.SystemLink.Clients.Tag.ITagSubscription.Close') the
subscription to stop receiving events.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription-Close'></a>
### Close() `method`

##### Summary

Closes server resources associated with the subscription. Further tag
writes will not trigger new events.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription-CloseAsync'></a>
### CloseAsync() `method`

##### Summary

Asynchronously closes server resources associated with the subscription.
Further tag writes will not trigger new events.

##### Returns

A task representing the asynchronous operation.

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter'></a>
## ITagWriter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Provides an interface for writing the current value of a single SystemLink tag.
Clients do not typically call methods on this interface directly and instead
pass it during construction of a [TagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter') such as
[BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-Write-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}-'></a>
### Write(path,type,value,timestamp) `method`

##### Summary

Writes a tag's value that's been serialized to a string. Clients do not typically
call this method directly. Use a [TagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter') instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to write. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The data type of the value to write. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag value to write, serialized as a string. |
| timestamp | [System.Nullable{System.DateTimeOffset}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.DateTimeOffset}') | A custom timestamp to associate with the value,
or null to have the server specify the timestamp. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` or `value` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `type` is invalid. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-ITagWriter-WriteAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-Nullable{System-DateTimeOffset}-'></a>
### WriteAsync(path,type,value,timestamp) `method`

##### Summary

Asynchronously writes a tag's value that's been serialized to a string.
Clients do not typically call this method directly. Use a
[TagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.TagValueWriter') instead.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to write. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The data type of the value to write. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag value to write, serialized as a string. |
| timestamp | [System.Nullable{System.DateTimeOffset}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.DateTimeOffset}') | A custom timestamp to associate with the value,
or null to have the server specify the timestamp. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` or `value` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `type` is invalid. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the writer has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagAggregates'></a>
## Int32TagAggregates `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the aggregate values for [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32')
tags that have [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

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

Wraps the ability to read a [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag's current and
aggregate values using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not an Int32 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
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

Wraps the ability to write an [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag's value
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be an [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not an Int32 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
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
using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate
a value reader specific to the data type of the tag to read, such as
[BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NonNumericTagValueReader`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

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
that has [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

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
using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate
a value reader specific to the data type of the tag to read, such as
[DoubleTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-NumericTagValueReader`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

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

<a name='T-NationalInstruments-SystemLink-Clients-Tag-RetentionType'></a>
## RetentionType `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents the different ways for the SystemLink tag historian to
retain the history of tag values.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Count'></a>
### Count `constants`

##### Summary

A set number of historical values for the tag are retained.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Duration'></a>
### Duration `constants`

##### Summary

Historical values for the tag are retained for a set number of days.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Invalid'></a>
### Invalid `constants`

##### Summary

An unknown or invalid tag retention type. Not a valid input to API
calls, but used to represent tags whose retention type isn't recognized.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-None'></a>
### None `constants`

##### Summary

No history for the tag's value is retained.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Permanent'></a>
### Permanent `constants`

##### Summary

All of the tag's values are retained until the tag is deleted.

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
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The value serialized as a string. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-SerializedTagWithAggregates-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-String,System-DateTimeOffset-'></a>
### #ctor(path,type,value,timestamp) `constructor`

##### Summary

Initializes an instance with value and timestamp.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag associated with the value. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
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
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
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
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The type of the value serialized as a string. |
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

Wraps the ability to read a [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag's current and
aggregate values using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a string tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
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

Wraps the ability to write a [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag's value
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a string tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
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
[CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true. Some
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

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs'></a>
## TagChangedEventArgs `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Contains event data for [](#E-NationalInstruments-SystemLink-Clients-Tag-ITagSubscription-TagChanged 'NationalInstruments.SystemLink.Clients.Tag.ITagSubscription.TagChanged') events.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(tag) `constructor`

##### Summary

Initializes an instance without a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader-'></a>
### #ctor(tag,reader) `constructor`

##### Summary

Initializes an instance with a [BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |
| reader | [NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader') | The tag reader containing the single [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool') value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader-'></a>
### #ctor(tag,reader) `constructor`

##### Summary

Initializes an instance with a [DoubleTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |
| reader | [NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DoubleTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DoubleTagValueReader') | The tag reader containing the single [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double') value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader-'></a>
### #ctor(tag,reader) `constructor`

##### Summary

Initializes an instance with a [Int32TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |
| reader | [NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-Int32TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.Int32TagValueReader') | The tag reader containing the single [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32') value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader-'></a>
### #ctor(tag,reader) `constructor`

##### Summary

Initializes an instance with a [StringTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |
| reader | [NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-StringTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.StringTagValueReader') | The tag reader containing the single [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String') value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader-'></a>
### #ctor(tag,reader) `constructor`

##### Summary

Initializes an instance with a [DateTimeTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |
| reader | [NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-DateTimeTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.DateTimeTagValueReader') | The tag reader containing the single [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime') value. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-'></a>
### #ctor(tag,reader) `constructor`

##### Summary

Initializes an instance with a [UInt64TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag that changed. |
| reader | [NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.UInt64TagValueReader') | The tag reader containing the single [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') value. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-BoolValue'></a>
### BoolValue `property`

##### Summary

Gets an object that reads the tag's new value, or null if the tag is not
a [Bool](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Bool 'NationalInstruments.SystemLink.Clients.Tag.DataType.Bool'). The reader only returns the single value
that changed and doesn't update the value on subsequent reads.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-DateTimeValue'></a>
### DateTimeValue `property`

##### Summary

Gets an object that reads the tag's new value, or null if the tag is not
a [DateTime](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-DateTime 'NationalInstruments.SystemLink.Clients.Tag.DataType.DateTime'). The reader only returns the single value
that changed and doesn't update the value on subsequent reads.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-DoubleValue'></a>
### DoubleValue `property`

##### Summary

Gets an object that reads the tag's new value, or null if the tag is not
a [Double](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Double 'NationalInstruments.SystemLink.Clients.Tag.DataType.Double'). The reader only returns the single value
that changed and doesn't update the value on subsequent reads.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-Int32Value'></a>
### Int32Value `property`

##### Summary

Gets an object that reads the tag's new value, or null if the tag is not
a [Int32](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Int32 'NationalInstruments.SystemLink.Clients.Tag.DataType.Int32'). The reader only returns the single value
that changed and doesn't update the value on subsequent reads.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-StringValue'></a>
### StringValue `property`

##### Summary

Gets an object that reads the tag's new value, or null if the tag is not
a [String](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-String 'NationalInstruments.SystemLink.Clients.Tag.DataType.String'). The reader only returns the single value
that changed and doesn't update the value on subsequent reads.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-Tag'></a>
### Tag `property`

##### Summary

Gets the metadata for the tag that changed.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagChangedEventArgs-UInt64Value'></a>
### UInt64Value `property`

##### Summary

Gets an object that reads the tag's new value, or null if the tag is not
a [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64'). The reader only returns the single value
that changed and doesn't update the value on subsequent reads.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagData'></a>
## TagData `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Contains the metadata for a SystemLink tag.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagData-#ctor-System-String-'></a>
### #ctor(path) `constructor`

##### Summary

Initializes an empty tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag's path, which uses a dot-separated
hierarchy to uniquely identify the tag on the server. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagData-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(path,type) `constructor`

##### Summary

Initializes the metadata.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag's path, which uses a dot-separated
hierarchy to uniquely identify the tag on the server. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The data type for the tag's values. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagData-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### #ctor(path,type,keywords,properties) `constructor`

##### Summary

Initializes the metadata with keywords and properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag's path, which uses a dot-separated
hierarchy to uniquely identify the tag on the server. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The data type for the tag's values. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The tag's keywords. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | The tag's properties. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates'></a>
### CollectAggregates `property`

##### Summary

Gets or sets whether the server should keep aggregate information
for the tag. The information collected depends on the tag's
[DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagData.DataType').

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType'></a>
### DataType `property`

##### Summary

Gets or sets the data type for the tag's values. Changing the type
of an existing tag requires deleting the tag and creating a new one
of a different type.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-Keywords'></a>
### Keywords `property`

##### Summary

Gets or sets the list of keywords associated with the tag.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path'></a>
### Path `property`

##### Summary

Gets the tag's path, which uses a dot-separated hierarchy to
uniquely identify the tag on the server.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-Properties'></a>
### Properties `property`

##### Summary

Gets or sets the properties associated with the tag.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionCount'></a>
### RetentionCount `property`

##### Summary

Gets or sets the number of historical values to retain when
[RetentionType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionType 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionType') is [Count](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Count 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.Count'),
or null to use the server-specified default of 10000.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionDays'></a>
### RetentionDays `property`

##### Summary

Gets or sets the number of days to keep a tag's historical values
when [RetentionType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionType 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionType') is [Duration](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-Duration 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.Duration'),
or null to use the server-specified default of 30 days.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionType'></a>
### RetentionType `property`

##### Summary

Gets or sets how the tag's historical values are retained by the
tag historian, if available. The [RetentionCount](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionCount 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionCount')
and [RetentionDays](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionDays 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionDays') properties can further customize
when values are removed from the historian.

##### Remarks

The tag historian is an optional component for SystemLink Server
installations, and is not available in SystemLink Cloud. The tag's
historical values are not retained when the tag historian is not
available, regardless of the retention type.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagData-CopyRetentionProperties-System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### CopyRetentionProperties(destination) `method`

##### Summary

Copies the tag's retention settings into `destination`.
Clients do not typically call this method directly.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| destination | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | The dictionary to copy into. Existing properties
with names in common with the retention properties will be overwritten. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `destination` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagData-ReplaceKeywords-System-Collections-Generic-IEnumerable{System-String}-'></a>
### ReplaceKeywords(keywords) `method`

##### Summary

Replaces all of the tag's [Keywords](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Keywords 'NationalInstruments.SystemLink.Clients.Tag.TagData.Keywords') with those
in `keywords`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The tag's new keywords, or null to clear all keywords. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagData-ReplaceProperties-System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### ReplaceProperties(properties) `method`

##### Summary

Replaces all of the tag's [Properties](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Properties 'NationalInstruments.SystemLink.Clients.Tag.TagData.Properties') with those
in `properties`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | The tag's new properties, or null to clear all properties. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions'></a>
## TagDataExtensions `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Contains helper extensions methods for manipulating [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-ClearRetention-NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### ClearRetention(tag) `method`

##### Summary

Clears all retention settings from the `tag`,
setting it to use a [RetentionType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionType 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionType') of
[None](#F-NationalInstruments-SystemLink-Clients-Tag-RetentionType-None 'NationalInstruments.SystemLink.Clients.Tag.RetentionType.None').

##### Returns

The `tag` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose retention will be cleared. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-SetRetentionCount-NationalInstruments-SystemLink-Clients-Tag-TagData,System-Int32-'></a>
### SetRetentionCount(tag,count) `method`

##### Summary

Sets the number of historical values to retain for the `tag`.

##### Returns

The `tag` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose retention will be set. |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of historical values to retain. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-SetRetentionDays-NationalInstruments-SystemLink-Clients-Tag-TagData,System-Int32-'></a>
### SetRetentionDays(tag,days) `method`

##### Summary

Sets the `tag`'s historical values to be retained
for the specified number of days.

##### Returns

The `tag` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose retention will be set. |
| days | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of days a historical value will be kept. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-ValidatePath-NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### ValidatePath(tag) `method`

##### Summary

Validates the path of `tag` as an input and returns it.
Clients do not typically call this method directly.

##### Returns

The validated path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose path will be validated. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if the tag's path is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataExtensions-ValidateType-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### ValidateType(tag,requiredType) `method`

##### Summary

Validates that the data type of `tag` matches `requiredType`.
Clients do not typically call this method directly.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to validate. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The data type required by the API. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate'></a>
## TagDataUpdate `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Contains information for updating parts of a tag's metadata on the server
when used with the [Update](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Update(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate})')
method. The update can add keywords, add new properties, change the value
of existing properties, modify the collect aggregates setting, and modify
retention settings. To remove a keyword or property, pass the entire
[TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') to the [Update](#M-NationalInstruments-SystemLink-Clients-Tag-ITagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}- 'NationalInstruments.SystemLink.Clients.Tag.ITagManager.Update(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData})')
method instead.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-#ctor-NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-'></a>
### #ctor(data,fields) `constructor`

##### Summary

Initializes an update by taking one or more fields from a [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The metadata to send to the server in the update. |
| fields | [NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields](#T-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields 'NationalInstruments.SystemLink.Clients.Tag.TagUpdateFields') | One or more fields to include in the update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `fields` has no fields or invalid fields. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-#ctor-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Collections-Generic-IReadOnlyCollection{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}-'></a>
### #ctor(path,dataType,keywords,properties) `constructor`

##### Summary

Initializes an update of a tag's keywords and/or properties. Keywords
and properties included in the update that are missing from the tag's
metadata on the server are added, and properties that exist with a
different value are replaced. At least one of `keywords`
or `properties` must be specified.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to update. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The data type of the tag to update. |
| keywords | [System.Collections.Generic.IReadOnlyCollection{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyCollection 'System.Collections.Generic.IReadOnlyCollection{System.String}') | The list of keywords that will be added to
the tag's metadata on the server, or null to not add any keywords. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | The properties that will be added to or
replaced in the tag's metadata on the server, or null to not
modify any properties. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | if both `keywords` and `properties` are null. |

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-CollectAggregates'></a>
### CollectAggregates `property`

##### Summary

Gets the [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') setting to send with
the update, or null to not send a value.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-DataType'></a>
### DataType `property`

##### Summary

Gets the data type for the tag's values.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-Keywords'></a>
### Keywords `property`

##### Summary

Gets the list of keywords to send with the update, or null to not
send any keywords.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-Path'></a>
### Path `property`

##### Summary

Gets the tag's path, which uses a dot-separated hierarchy to
uniquely identify the tag on the server.

<a name='P-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate-Properties'></a>
### Properties `property`

##### Summary

Gets the properties send with the update, or null to not send any properties.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagManager'></a>
## TagManager `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Provides an [ITagManager](#T-NationalInstruments-SystemLink-Clients-Tag-ITagManager 'NationalInstruments.SystemLink.Clients.Tag.ITagManager') over HTTP or HTTPS for creating,
reading, and querying tags on a SystemLink instance.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a tag manager for communicating with the web server specified by SystemLink Client.
The system must be either be registered to a SystemLink Server, or it must be a SystemLink server itself.

##### Parameters

This constructor has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the current system cannot communicate with a SystemLink Server,
or if the configuration provided by SystemLink Client cannot be found. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-#ctor-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-'></a>
### #ctor(configuration) `constructor`

##### Summary

Initializes a tag manager for communicating with the web server
specified in `configuration`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| configuration | [NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration') | Defines the web server to connect to and
information about how to connect. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `configuration` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateSelection-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### CreateSelection(tags) `method`

##### Summary

Creates an [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection') that initially contains the
given `tags` without retrieving any additional
data from the server.

##### Returns

The created selection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to include in the selection. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given `tags` is null or has an invalid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateWriter-System-Int32-'></a>
### CreateWriter(bufferSize) `method`

##### Summary

Creates a tag writer that buffers tag values until [SendBufferedWrites](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
is called or until `bufferSize` writes have been buffered,
at which point the writes will be sent automatically.

##### Returns

The created writer. Dispose of the write to free resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of tag writes to buffer before
automatically sending them to the server. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `bufferSize` is less than one. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateWriter-System-TimeSpan-'></a>
### CreateWriter(maxBufferTime) `method`

##### Summary

Creates a tag writer that buffers tag values until [SendBufferedWrites](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
is called or until `maxBufferTime` time has past since
buffering a value, at which point the writes will be sent automatically.

##### Returns

The created writer. Dispose of the write to free resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxBufferTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The amount of time before writes are sent. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `maxBufferTime` is less than one millisecond. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-CreateWriter-System-Int32,System-TimeSpan-'></a>
### CreateWriter(bufferSize,maxBufferTime) `method`

##### Summary

Creates a tag writer that buffers tag values until [SendBufferedWrites](#M-NationalInstruments-SystemLink-Clients-Tag-IBufferedTagWriter-SendBufferedWrites 'NationalInstruments.SystemLink.Clients.Tag.IBufferedTagWriter.SendBufferedWrites')
is called, `bufferSize` writes have been buffered,
or `maxBufferTime` time has past since buffering a
value, at which point the writes will be sent automatically.

##### Returns

The created writer. Dispose of the write to free resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| bufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of tag writes to buffer before
automatically sending them to the server. |
| maxBufferTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The amount of time before writes are sent. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `bufferSize` is less than one. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `maxBufferTime` is less than one millisecond. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Delete-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### Delete(tags) `method`

##### Summary

Deletes one or more tags from the server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` contains null tags or ones with invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Delete-System-Collections-Generic-IEnumerable{System-String}-'></a>
### Delete(paths) `method`

##### Summary

Deletes one or more tags from the server by path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The paths of the tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-DeleteAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### DeleteAsync(tags) `method`

##### Summary

Asynchronously deletes one or more tags from the server.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` contains null tags or ones with invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-DeleteAsync-System-Collections-Generic-IEnumerable{System-String}-'></a>
### DeleteAsync(paths) `method`

##### Summary

Asynchronously deletes one or more tags from the server by path.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The paths of the tags to delete. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Dispose'></a>
### Dispose() `method`

##### Summary

Releases resources associated with the tag manager.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String[]-'></a>
### Open(paths) `method`

##### Summary

Queries the server for the metadata for the given tag `paths`
and returns the results in an [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection').

##### Returns

The created selection with [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') containing the metadata.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The paths of the tags to include in the selection. May
include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given `paths` is null or invalid. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains duplicate paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String-'></a>
### Open(path) `method`

##### Summary

Queries the server for the metadata of an existing tag.
The call fails if the tag doesn't exist.

##### Returns

Information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### Open(path,type) `method`

##### Summary

Queries the server for the metadata of a tag, creating it if it doesn't
already exist. The call fails if the tag already exists as a different
type than specified.

##### Returns

Information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Open-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean-'></a>
### Open(path,type,create) `method`

##### Summary

Queries the server for the metadata of a tag, optionally creating
it if it doesn't already exist. The call fails if the tag already
exists as a different type than specified or if it doesn't
exist and `create` is false.

##### Returns

Information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |
| create | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to create the tag if it doesn't already exist, false to fail if it doesn't exist. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String[]-'></a>
### OpenAsync(paths) `method`

##### Summary

Asynchronously queries the server for the metadata for the given tag
`paths` and returns the results in an [ITagSelection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagSelection 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection').

##### Returns

A task representing the asynchronous operation. On success, contains the created selection
with [Metadata](#P-NationalInstruments-SystemLink-Clients-Tag-ITagSelection-Metadata 'NationalInstruments.SystemLink.Clients.Tag.ITagSelection.Metadata') containing the metadata.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The paths of the tags to include in the selection. May
include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any of the given `paths` is null or invalid. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains duplicate paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String-'></a>
### OpenAsync(path) `method`

##### Summary

Asynchronously queries the server for the metadata of an existing tag.
The call fails if the tag doesn't exist.

##### Returns

A task representing the asynchronous operation. On success, contains information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### OpenAsync(path,type) `method`

##### Summary

Asynchronously queries the server for the metadata of a tag, creating
it if it doesn't already exist. The call fails if the tag already
exists as a different type than specified.

##### Returns

A task representing the asynchronous operation. On success, contains information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-OpenAsync-System-String,NationalInstruments-SystemLink-Clients-Tag-DataType,System-Boolean-'></a>
### OpenAsync(path,type,create) `method`

##### Summary

Asynchronously queries the server for the metadata of a tag, optionally
creating it if it doesn't already exist. The call fails
if the tag already exists as a different type than specified or if
it doesn't exist and `create` is false.

##### Returns

A task representing the asynchronous operation. On success, contains information about the tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to open. |
| type | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag. |
| create | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to create the tag if it doesn't already exist, false to fail if it doesn't exist. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `type` is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Int32,System-Int32-'></a>
### Query(skip,take) `method`

##### Summary

Queries the server for available tags.

##### Returns

A [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `skip` is negative. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `take` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String}-'></a>
### Query(paths) `method`

##### Summary

Queries the server for available tags matching the given paths.

##### Returns

A [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32-'></a>
### Query(paths,skip,take) `method`

##### Summary

Queries the server for available tags matching the given paths.

##### Returns

A [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `skip` is negative. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `take` is negative. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}-'></a>
### Query(paths,keywords,properties) `method`

##### Summary

Queries the server for available tags matching the given criteria.

##### Returns

A [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Query-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32-'></a>
### Query(paths,keywords,properties,skip,take) `method`

##### Summary

Queries the server for available tags matching the given criteria.

##### Returns

A [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `skip` is negative. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `take` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Int32,System-Int32-'></a>
### QueryAsync(skip,take) `method`

##### Summary

Asynchronously queries the server for available tags.

##### Returns

A task representing the asynchronous operation. On success, contains
a [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `skip` is negative. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `take` is negative. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String}-'></a>
### QueryAsync(paths) `method`

##### Summary

Asynchronously queries the server for available tags matching the given paths.

##### Returns

A task representing the asynchronous operation. On success, contains
a [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Int32,System-Int32-'></a>
### QueryAsync(paths,skip,take) `method`

##### Summary

Asynchronously queries the server for available tags matching the given paths.

##### Returns

A task representing the asynchronous operation. On success, contains
a [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result. May include glob-style wildcards. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` is empty or contains any invalid paths. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `skip` is negative. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `take` is negative. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String}-'></a>
### QueryAsync(paths,keywords,properties) `method`

##### Summary

Asynchronously queries the server for available tags matching the given criteria.

##### Returns

A task representing the asynchronous operation. On success, contains
a [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-QueryAsync-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IReadOnlyDictionary{System-String,System-String},System-Int32,System-Int32-'></a>
### QueryAsync(paths,keywords,properties,skip,take) `method`

##### Summary

Asynchronously queries the server for available tags matching the given criteria.

##### Returns

A task representing the asynchronous operation. On success, contains
a [ITagQueryResultCollection](#T-NationalInstruments-SystemLink-Clients-Tag-ITagQueryResultCollection 'NationalInstruments.SystemLink.Clients.Tag.ITagQueryResultCollection') containing the
first page of results. Enumerating the collection will retrieve
additional pages according to the `take` parameter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| paths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of tag paths to include in the result, or null to include all tags. May include glob-style wildcards. |
| keywords | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | List of keywords that tags must have, or null. |
| properties | [System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary 'System.Collections.Generic.IReadOnlyDictionary{System.String,System.String}') | Mapping of properties and their values that tags must have, or null. |
| skip | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to initially skip in the results. |
| take | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of tags to include in each page of results. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `paths` contains any invalid paths. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `skip` is negative. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `take` is negative. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `paths` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Refresh-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### Refresh(tags) `method`

##### Summary

Populates the given `tags` with the latest metadata
from the server. Only the [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path') needs to be
initialized. Tags that don't exist on the server will have their
[DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagData.DataType') set to [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to refresh. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any `tags` are null or have invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-RefreshAsync-NationalInstruments-SystemLink-Clients-Tag-TagData[]-'></a>
### RefreshAsync(tags) `method`

##### Summary

Asynchronously populates the given `tags` with
the latest metadata from the server. Only the [Path](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Path 'NationalInstruments.SystemLink.Clients.Tag.TagData.Path')
needs to be initialized. Tags that don't exist on the server
will have their [DataType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-DataType 'NationalInstruments.SystemLink.Clients.Tag.TagData.DataType') set to [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown').

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [NationalInstruments.SystemLink.Clients.Tag.TagData[]](#T-NationalInstruments-SystemLink-Clients-Tag-TagData[] 'NationalInstruments.SystemLink.Clients.Tag.TagData[]') | The tags to refresh. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if any `tags` are null or have invalid paths. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### Update(tags) `method`

##### Summary

Updates the metadata of one or more tags on the server, replacing
any existing metadata and creating tags that don't exist. The call
fails if any of the tags already exist as a different data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-Update-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}-'></a>
### Update(updates) `method`

##### Summary

Updates the metadata of one or more tags on the server, creating
tags that don't exist and merging existing keywords, properties,
and settings specified in the [TagDataUpdate](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate') for tags
that already exist. The call fails if any of the tags already exist
as a different data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| updates | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}') | The tag metadata updates to send. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `updates` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `updates` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagData}-'></a>
### UpdateAsync(tags) `method`

##### Summary

Asynchronously updates the metadata of one or more tags on the server,
replacing any existing metadata and creating tags that don't exist.
The call fails if any of the tags already exist as a different data type.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tags | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagData}') | The tags to update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tags` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `tags` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagManager-UpdateAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate}-'></a>
### UpdateAsync(updates) `method`

##### Summary

Asynchronously updates the metadata of one or more tags on the server,
creating tags that don't exist and merging existing keywords,
properties, and settings specified in the [TagDataUpdate](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate')
for tags that already exist. The call fails if any of the tags already
exist as a different data type.

##### Returns

A task representing the asynchronous operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| updates | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate}') | The tag metadata updates to send. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `updates` is empty or contains any invalid tags. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `updates` is null. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | if the reader has been disposed. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagPathUtilities'></a>
## TagPathUtilities `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Contains helper methods for interacting with tag paths.

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagPathUtilities-Validate-System-String-'></a>
### Validate(path) `method`

##### Summary

Validates `path` as an input tag path.
Clients do not typically need to call this method directly.

##### Returns

The validated path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag path to validate. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if the path is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-TagPathUtilities-ValidateQuery-System-String-'></a>
### ValidateQuery(path) `method`

##### Summary

Validates `path` as a tag path query.
Clients do not typically need to call this method directly.

##### Returns

The validated path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag path to validate. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if the path is invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields'></a>
## TagUpdateFields `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag

##### Summary

Represents the various [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') fields that may be included
in a [TagDataUpdate](#T-NationalInstruments-SystemLink-Clients-Tag-TagDataUpdate 'NationalInstruments.SystemLink.Clients.Tag.TagDataUpdate'). Fields that aren't included are left
unmodified when updates are sent to the server.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-All'></a>
### All `constants`

##### Summary

Specifies that all fields in the [TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') should be
included in the update. Keywords and properties that already exist
on the server will not be removed, even if they are missing from the
update.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-CollectAggregates'></a>
### CollectAggregates `constants`

##### Summary

Specifies that the tag's [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates')
setting will be modified on the server.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-Keywords'></a>
### Keywords `constants`

##### Summary

Specifies that entries in the [Keywords](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Keywords 'NationalInstruments.SystemLink.Clients.Tag.TagData.Keywords') that
are missing from the tag's metadata on the server will be added.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-Properties'></a>
### Properties `constants`

##### Summary

Specifies that entries in the [Properties](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-Properties 'NationalInstruments.SystemLink.Clients.Tag.TagData.Properties') that
are missing from or different in the tag's metadata on the server
will be added or replaced.

<a name='F-NationalInstruments-SystemLink-Clients-Tag-TagUpdateFields-Retention'></a>
### Retention `constants`

##### Summary

Specifies that the tag's [RetentionType](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionType 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionType'),
[RetentionCount](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionCount 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionCount'), and [RetentionDays](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-RetentionDays 'NationalInstruments.SystemLink.Clients.Tag.TagData.RetentionDays')
settings will be modified on the server.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader'></a>
## TagValueReader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Values

##### Summary

Represents the ability to read a single tag's value using
an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate a
value reader specific to the data type of the tag to read, such as
[BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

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

Gets the underlying [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') for reading values.

<a name='T-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2'></a>
## TagValueReaderGeneric\`2 `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Tag.Core

##### Summary

Represents the ability to read the value of a generic type of tag
using a [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader'). This is an abstract class. Instantiate
a value reader specific to the data type of the tag to write, such as
[BoolTagValueReader](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueReader 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose values will be read. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueReaderGeneric`2-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(reader,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag whose values will be read. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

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
an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter'). This is an abstract class. Instantiate a
value writer specific to the data type of the tag to write, such as
[BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the written values. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag path to associate with the written values. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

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
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter'). This is an abstract class. Instantiate
a value writer specific to the data type of the tag to write, such as
[BoolTagValueWriter](#T-NationalInstruments-SystemLink-Clients-Tag-Values-BoolTagValueWriter 'NationalInstruments.SystemLink.Clients.Tag.Values.BoolTagValueWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,tag,requiredType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the written values. |
| requiredType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The required data type of `tag`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a tag of the required type with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `requiredType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Core-TagValueWriterGeneric`1-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String,NationalInstruments-SystemLink-Clients-Tag-DataType-'></a>
### #ctor(writer,path,dataType) `constructor`

##### Summary

Initializes an instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The tag path to associate with the written values. |
| dataType | [NationalInstruments.SystemLink.Clients.Tag.DataType](#T-NationalInstruments-SystemLink-Clients-Tag-DataType 'NationalInstruments.SystemLink.Clients.Tag.DataType') | The expected data type of the tag referenced by `path`. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is not a valid tag path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | if `dataType` is [Unknown](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-Unknown 'NationalInstruments.SystemLink.Clients.Tag.DataType.Unknown'). |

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

Represents the aggregate values for [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64')
tags that have [CollectAggregates](#P-NationalInstruments-SystemLink-Clients-Tag-TagData-CollectAggregates 'NationalInstruments.SystemLink.Clients.Tag.TagData.CollectAggregates') set to true.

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

Wraps the ability to read a [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag's current and
aggregate values using an [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(reader,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag whose value will be read. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a UInt64 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `reader` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueReader-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagReader,System-String-'></a>
### #ctor(reader,path) `constructor`

##### Summary

Initializes an instance. Tag reads will fail if `path` does
not identify an existing [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [NationalInstruments.SystemLink.Clients.Tag.ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') | The [ITagReader](#T-NationalInstruments-SystemLink-Clients-Tag-ITagReader 'NationalInstruments.SystemLink.Clients.Tag.ITagReader') to use when reading values. |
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

Wraps the ability to write a [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag's value
using an [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter').

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,NationalInstruments-SystemLink-Clients-Tag-TagData-'></a>
### #ctor(writer,tag) `constructor`

##### Summary

Initializes an instance. The tag must be a [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| tag | [NationalInstruments.SystemLink.Clients.Tag.TagData](#T-NationalInstruments-SystemLink-Clients-Tag-TagData 'NationalInstruments.SystemLink.Clients.Tag.TagData') | The tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `tag` is not a UInt64 tag with a valid path. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `tag` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-Tag-Values-UInt64TagValueWriter-#ctor-NationalInstruments-SystemLink-Clients-Tag-ITagWriter,System-String-'></a>
### #ctor(writer,path) `constructor`

##### Summary

Initializes an instance. Tag writes will fail if `path`
does not identify an existing [UInt64](#F-NationalInstruments-SystemLink-Clients-Tag-DataType-UInt64 'NationalInstruments.SystemLink.Clients.Tag.DataType.UInt64') tag.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| writer | [NationalInstruments.SystemLink.Clients.Tag.ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') | The [ITagWriter](#T-NationalInstruments-SystemLink-Clients-Tag-ITagWriter 'NationalInstruments.SystemLink.Clients.Tag.ITagWriter') to use when writing values. |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the tag to associate with the value. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty or invalid. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `writer` or `path` is null. |
