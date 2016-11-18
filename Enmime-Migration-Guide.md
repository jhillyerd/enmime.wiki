Things you will likely need to update in your code:

## Import

    import "github.com/jhillyerd/go.enmime"

becomes:

    import "github.com/jhillyerd/enmime"

## Envelope

    var body *enmime.MIMEBody
    body, err = enmime.ParseMIMEBody(msg)

becomes:

    var env *enmime.Envelope
    env, err = enmime.EnvelopeFromMessage(msg)

## Part

    var part *enmime.MIMEPart
    part, err = ParseMIME(reader)
    from := part.Header().Get("From")

becomes:

    var part *enmime.Part
    part, err = ReadParts(reader)
    from := part.Header.Get("From")

## Part Content

    var content []byte
    content = part.Content()
    // or
    writer.Write(part.Content())

becomes:

    var content []byte
    content, err = ioutil.ReadAll(part)
    // or
    io.Copy(writer, part)
