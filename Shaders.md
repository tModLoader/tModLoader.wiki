sampler uImage0 : register(s0);
float uHue; // 0.0 to 1.0

float3 HueShift(float3 color, float shift)
{
    // Convert RGB to HSV, rotate hue, convert back
    float4 K = float4(0.0, -1.0 / 3.0, 2.0 / 3.0, -1.0);
    float4 p = lerp(float4(color.bg, K.wz), float4(color.gb, K.xy), step(color.b, color.g));
    float4 q = lerp(float4(p.xyw, color.r), float4(color.r, p.yzx), step(p.x, color.r));
    float d = q.x - min(q.w, q.y);
    float e = 1.0e-10;
    float3 hsv = float3(abs(q.z + (q.w - q.y) / (6.0 * d + e)), d / (q.x + e), q.x);

    hsv.x = frac(hsv.x + shift); // rotate hue

    // HSV back to RGB
    float4 K2 = float4(1.0, 2.0 / 3.0, 1.0 / 3.0, 3.0);
    float3 p2 = abs(frac(hsv.xxx + K2.xyz) * 6.0 - K2.www);
    return hsv.z * lerp(K2.xxx, clamp(p2 - K2.xxx, 0.0, 1.0), hsv.y);
}

float4 PixelShader(float2 uv : TEXCOORD0) : COLOR0
{
    float4 color = tex2D(uImage0, uv);
    if (color.a == 0.0) return color; // preserve transparency
    color.rgb /= color.a;             // un-premultiply alpha
    color.rgb = HueShift(color.rgb, uHue);
    color.rgb *= color.a;             // re-premultiply
    return color;
}

technique Technique1
{
    pass Pass1
    {
        PixelShader = compile ps_2_0 PixelShader();
    }
}