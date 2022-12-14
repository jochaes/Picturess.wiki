# Nuitka
For more info on how to generate a .exe file go to [Nuitka Documentation Page ](https://nuitka.net/doc/user-manual.html)

_Run these commands inside the src folder_

## Windows Command 

* With Command Line

      py -m nuitka --standalone--output-dir=../build/dist --windows-icon-from-ico=../images/logo.ico --include-data-files=./*.kv=./ --include-data-files=../resources/*.json=./ --include-data-files=../resources/*.png=./ --python-flag=-O Picturess.py



* Without command line 

      py -m nuitka --standalone--windows-disable-console --output-dir=../build/dist --windows-icon-from-ico=../images/logo.ico --include-data-files=./*.kv=./ --include-data-files=../resources/*.json=./ --include-data-files=../resources/*.png=./ --python-flag=-O Picturess.py




***

# PyInstaller
For more info on how to generate a .exe file go to [PyInstaller Documentation Page ](https://pyinstaller.org/en/stable/)

_There is a way to run these .spec files, they used to work great, but nowadays Nuitka is the one I use_


## Windows Spec
    from kivy_deps import sdl2, glew

    #to acive virtual enviromnet on windows 
    # source virt/Scripts/activate

    #To run the specs 
    #pyinstaller Picturess.spec -y

    # -*- mode: python ; coding: utf-8 -*-

    block_cipher = None

    a = Analysis(
        ['Picturess.py'],
        pathex=[],
        binaries=[],
        datas=[],
        hiddenimports=[],
        hookspath=[],
        hooksconfig={},
        runtime_hooks=[],
        excludes=[],
        win_no_prefer_redirects=False,
        win_private_assemblies=False,
        cipher=block_cipher,
        noarchive=False,
    )
    pyz = PYZ(a.pure, a.zipped_data, cipher=block_cipher)

    #a.datas += [('Code\Picturess.kv', 'C:\\kivygui\\Picturess\Picturess.kv', 'DATA')]

    exe = EXE(
        pyz,
        a.scripts,
        [],
        exclude_binaries=True,
        name='Picturess',
        debug=False,
        bootloader_ignore_signals=False,
        strip=False,
        upx=True,
        console=False,
        disable_windowed_traceback=False,
        argv_emulation=False,
        target_arch=None,
        codesign_identity=None,
        entitlements_file=None,
        icon='logo.ico',
    )
    coll = COLLECT(
        exe,
        Tree('C:\\kivygui\\Picturess\\'),
        a.binaries,
        a.zipfiles,
        a.datas,
        *[Tree(p) for p in (sdl2.dep_bins + glew.dep_bins)],
        strip=False,
        upx=True,
        upx_exclude=[],
        name='Picturess',
    )



## Mac Spec
    block_cipher = None
    from kivy.tools.packaging.pyinstaller_hooks import get_deps_all, hookspath, runtime_hooks, get_deps_minimal



    a = Analysis(['Picturess.py'],
                pathex=['../testpackaging'],
                win_no_prefer_redirects=False,
                win_private_assemblies=False,
                cipher=block_cipher,
                hookspath=hookspath(),
                runtime_hooks=runtime_hooks(),
                **get_deps_all())


    pyz = PYZ(a.pure, a.zipped_data,
                cipher=block_cipher)
    exe = EXE(pyz,
            a.scripts,
            exclude_binaries=True,
            name='Picturess',
            debug=False,
            strip=False,
            upx=True,
            console=False )


    coll = COLLECT(exe, Tree('.'),
                #Tree('/Library/Frameworks/SDL2.framework/Versions/A/Frameworks/FreeType.framework'),
                a.binaries,
                a.zipfiles,
                a.datas,
                strip=False,
                upx=True,
                codesign_identity='Picturess_Josue',
                name='Picturess')

    app = BUNDLE(coll,
                name='Picturess.app',
                icon='logo.ico',
            bundle_identifier=None)
