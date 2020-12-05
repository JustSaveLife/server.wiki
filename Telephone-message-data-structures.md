# Telephone message data structures

## Request
{
    age: number,
    fullName: String,
    weight: Number,
    gender: String,
    episodeTime: Date in ms,
    symptompsDefinitionTime: Date in ms,
    symptomps: {
        mozok: {
            speech: Number,
            eyeDeviation: Number,
            denielOfHalfOfBody: Number,
            face: Number,
            upperLimb: Number,
            lowerLimb: Number
        },
        glazgowScale: Number
    },
    pathologies: String[],
    measurements: {
        arterialPressure: String,
        sugarLevel: Number,
        temperature: Number,
        ekg: String
    },
    medicines: String[]
}

## Response
{
  resolved: boolean;
  data?: {
    solution: string;
    hospitals: {
      name: string;
      address: string;
      phone: string;
      coordinates: {
        lat: string,
        long: string,
      }
    }
  };
  error?: string;
}