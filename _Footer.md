using Terraria;
using Terraria.ModLoader;

namespace ExtraHealthMod
{
    public class ExtraHealthPlayer : ModPlayer
    {
        public override void UpdateMaxLife()
        {
            // Увеличиваем максимум жизней
            Player.statLifeMax2 += 1000000000;
        }
    }
}
