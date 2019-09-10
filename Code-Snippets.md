## Calculate file checksum:

uint32_t checksum(std::ifstream& file)

{
    
uint32_t checksum = 0;

    unsigned shift = 0;

    for (uint32_t ch = file.get(); file; ch = file.get()) {

        checksum += (ch << shift);

        shift += 8;

        if (shift == 32) {

            shift = 0;

        }

    }

    return checksum;

}

[IDXGI Factory Sample](https://cpp.hotexamples.com/examples/-/IDXGIFactory/-/cpp-idxgifactory-class-examples.html)