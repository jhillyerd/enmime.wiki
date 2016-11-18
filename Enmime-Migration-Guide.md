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

    *enmime.MIMEPart

becomes:

    *enmime.Part